# Proposed architecture for handling yasw clients (from the server's point of view)

From the server's point of view, a client is nothing but a set of static assets to be served up. The server doesn't really care about the fact that those assets include Javascript code which will connect back to the server. It just needs to know where to find the assets, and when to serve them up.

This proposal doesn't address the 'when to serve them up' part; I expect we'll do something like a path convention: `https://server.net/clients/angularjs-client`, `https://server.net/clients/react-client`, etc. But that's not important right now.

The basic idea is that we install clients into the server as npm packages, and then the server looks in the `package.json` data to figure out what clients have been installed, and where their compiled assets are. It then adds each of those clients' assets to its routes table, under the correct location (following the above path idea, or whatever we decide on instead of that).

I was originally wanting to add another section to `package.json` like `devDependancies`, but `npm` doesn't seem to support that sort of thing.

So, instead, I suggest:

1. Clients are independent `npm` packages.
1. They are listed in the `package.json` file's `config` section, under a suitable key (e.g. `'yasw-clients'`). This implies that the server can only use clients that we've 'approved' by listing them in the config section.
1. It's up to whoever is installing the server to also do a `npm install` for at least one client. We should check and do something not-stupid if there are no clients installed at server startup time. We could maybe add a GUI for this later if we wanted.
1. At startup, the server retrieves the list of clients from the config section, and then checks the npm metadata to see which of them are installed and where. It then adds routing table entries as necessary to hook up the installed clients. See https://nodejs.org/api/modules.html#modules_require_resolve_request_options for looking up npm modules.