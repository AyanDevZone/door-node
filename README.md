# Door access check, Node liveness version

Opens an access-controlled door for enrolled staff. This is the Node liveness version, written in JavaScript.

Reader captures, the on-site service matches against the enrolled list, and the controller gets a yes or no.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Things to know

There is no auth on this endpoint. Put it behind something before you expose it.

Feel free to copy any of this into your own project.
