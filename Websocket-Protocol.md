> **Important Note:** This documentation is a work-in-progress.  
> As such, it might have inaccurate or incomplete information.  
> The protocol is also still in flux so it may change.  
> Contact **TheTechRobo** on hackint or Libera.chat IRC for help.

Currently missing from the documentation: logging

The client-server protocol for #burnthetwitch is fairly simple. It uses an architecture very similar to that of Seesaw, which is Archive Team's standard toolkit. I decided not to use Seesaw because it isn't very well documented and I didn't want to have to build an IRC bot around it. 

Client and server communicate using a **websocket**. There is a simple handshake currently consisting of one message (it will be extended later but I'm a lazyass):

<pre>
<b>Client</b>: {"type": "afternoon", "auth": "<access token>", "version": "<pipeline version>"}
</pre>

If you do not authenticate properly, your messages will be ignored. Furthermore, if you provide an invalid authentication token, it will automatically notify the IRC channel.

From then on, pings look like this:

<pre>
<b>If the client sends the ping</b>: {"type": "ping"}
<b>If the server sends the ping</b>: {"type": "godot", "method": "ping"}
</pre>

If one end of the connection receives a ping, the other end of the connection should respond with one.

**Note:** The handshake is one thing that I really want to change. Additionally, the ping mechanism will likely be turned into actual WebSocket pings rather than JSON messages.

From then on, the client can request an item:

<pre>
<b>Client:</b> {"type": "get"}
</pre>

The server then responds with the item.

<pre>
<b>Server:</b> {"type": "item", "item": "123456789", "started_by": "TheTechRobo", ...}
</pre>

Failure conditions:

<pre>
<b>Generic "can't provide an item" error:</b> {"type": "item", "item": "", "started_by": "", ...}
<b>If more details can be provided:      </b> {"type": "item", "item": "", "started_by": "", ..., "suppl": "Supplemental Information"}
</pre>

The `suppl` field will be populated if the tracker can provide more details about the error. If no `suppl` field is returned, it should output a generic "no items found" error message. If a `suppl` field is returned but the client does not understand it, the client should either output it or output a generic "no items found" error message.

Current possible `suppl` values:

- `NO_NEW_SERVES`: The tracker has been manually paused.
- `RATE_LIMITING`: The tracker is refusing to provide an item because the global rate-limit has been reached.
- `ENHANCE_YOUR_CALM`: You have requested a lot of items in a short amount of time.
- `TOO_MANY_ERRORS`: You have returned a high amount of errors in a short amount of time. The tracker does not want to hand out items to a broken client. This will go away eventually, or if you restart the client, however your error threshold may be temporarily lowered.
- `ERROR`: Tracker experienced an internal error or database malfunction.

Once the client has received the item, it should process it. A client can feed new items to the tracker:

<pre>
<b>Client:</b> {"type": "feed", "item": "https://transfer.archivete.am/...", "item_for": "The item identifier responsible for queuing", "user": "Whoever queued the original item", "reason": "Why the item is being queued"}
</pre>

Note that there is currently no acknowledgement. Also, in future, the `user`, `item_for`, and `reason` fields will likely be ignored and populated by the server.

An item can issue a warning about the item in the IRC channel:

<pre>
<b>Client:</b> {"type": "warn", "item": "xxx", "person": "TheTechRobo", "message": "You're a loser."}
</pre>

If a fatal error occurs, the client can report it to the server:

<pre>
<b>Client:</b> {"type": "error", "item": "<Failed item's name>", "id": "<Failed item's identifier>", "reason": "Short text describing why it happened."}
</pre>

There is currently no acknowledgement for that.

### Uploading

First you need to negotiate a maximum chunk size with the server:

<pre>
<b>Client:</b> {"type": "negotiate", "method": "chunk_size"}
<b>Server:</b> {"type": "negotiate", "result": 8192}
</pre>

`result` is in bytes. Note that this is a maximum and the client can opt to use a lower chunk size if it feels it is necessary. There is no need to tell the server what your final chunk size is, and you can vary it between chunks (provided that you stay below the limit).

Now ensure that the server can handle the file:

<pre>
<b>Client:</b> {"type": "upload", "method": "preflight", "approxSize": 42000}
</pre>

`approxSize` should be an estimate of the total size on-disk of the uploaded file **uncompressed**. This is **not** an estimate of network transfer required!

If the server cannot fulfill the upload request, it should respond accordingly:

<pre>
<b>Server:</b> {"type": "nak", "suppl": "OUT_OF_SPACE"}
</pre>

(Remember that `suppl` can have anything. If you don't recognise the value of `suppl`, you can always output a generic error message.)

Otherwise, the server can give the green light:

<pre>
<b>Server:</b> {"type": "mes"}
</pre>

While the upload protocol supports any file format - it's really just writing whatever you tell it to to disk - the server may have arbitrary limitations. As used in #burnthetwitch, only gzip-compressed tarballs are supported.

To write a chunk:

<pre>
<b>Client:</b> {"type": "chunk", "data": "<base85-encoded data>", "size": 8192, "num": 0}
</pre>

The implementation of base85 you can refer to is Python's `base64.b85encode` function. `size` should be the chunk size, **before** the base85 encoding. `num` should be a sequence number - the server will respond with it in the acknowledgement.

If an error occured:

<pre>
<b>Server:</b> {"type": "upload_nak"}
</pre>

Because of the hash verification later on, it is OK to continue (worst case scenario, it gets corrupted and you redo the upload).

If the chunk was written successfully:

<pre>
<b>Server:</b> {"type": "upload_ack"}
</pre>

Once the client has sent all of its data, it should verify the hash of the file:

<pre>
<b>Client:</b> {"type": "verify", "hash": {"type": "sha256", "payload": "..."}}
<b>Server (when the match was successful):</b> {"type": "verify_result", "res": "match"}
<b>Server (when  match wasn't successful):</b> {"type": "verify_result", "res": "<something else>"}
</pre>

The client can now tell the server that it has finished and that the server can start processing:

<pre>
<b>Client:</b> {"type": "fin", "chan": "abcdefg"}
<b>Server:</b> {"type": "fin_ack"}
</pre>

`chan` should be the Twitch channel that the grab refers to.

The client now must request the status until it is FINISHED:

<pre>
<b>Client:</b> {"type": "upload_satuts"}
<b>Server:</b> {"type": "upload_status", "status": "SOMETHING"}
</pre>

Throughout this process `upload_log` messages can be sent to the client to, well, log the upload pipeline. It has a `payload` field that is whatever the log entry is. In future, sending `upload_satuts` to the server will be a no-op and it will tell you the status as it changes.

And now you're all done!