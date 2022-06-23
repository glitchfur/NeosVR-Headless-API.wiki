# NeosVR-Headless-API

This is the wiki for **NeosVR-Headless-API**. It is a Python wrapper and API for the NeosVR headless client which enables programmatic control, both locally and remotely.

At the moment, this library will only work on **Linux** systems. Please make sure your Mono version is up to date and that you're able to launch the headless client by itself first before attempting to use this library.

If you're ready to jump right in, check out the [[Getting started]] page.

Also, check out [[Issues and known bugs]] for stuff to be aware of.

Finally, [online documentation](https://docs.glitchfur.net/NeosVR-Headless-API) explaining all the methods available and their syntax.

## FAQ

### What is a "wrapper?"

NeosVR-Headless-API starts the headless client itself and hooks into the console to "type" commands, and it captures the output of those commands. In other words, it "wraps" around the headless client console and assumes total control of it. This means this library can be used on a completely vanilla headless client - no plugins required.

### What projects or events have used this?

This library was the backbone of hosting **Virtual BLFC**, a virtual event held by [Biggest Little Fur Con](https://goblfc.org) which was the first event in Neos of its scale. The event consisted of multiple headless clients on multiple servers, all using NeosVR-Headless-API. It is proven to work well over extended periods of time.
