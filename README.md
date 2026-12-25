## About

This is an addon for [qToggleServer](https://github.com/qtoggle/qtoggleserver).

It allows sending values from qToggleServer to [ThingSpeak](https://thingspeak.com/).


## Install

Install the `qtoggleserver-thingspeak` package as shown in
[Add-ons](https://github.com/qtoggle/qtoggleserver/wiki/Add-ons#installation), then restart qToggleServer.


## Usage

You'll need an account on [ThingSpeak](https://thingspeak.com/), with a channel. The page of the channel shows its
_Write API Key_.

In qToggleServer, open _Event Handlers_, choose _Add Event Handler_ and pick _ThingSpeak_ as the driver. The form
describes each field.

_Fields_ tells which port goes to which of the 8 fields of the channel. There's no field for the channel itself, since
the API key belongs to one channel only.

Set either _Period_ or _Minimum Period_, but not both:

 * With a _Period_, the last values of all ports are sent regularly, even if they haven't changed.
 * With a _Minimum Period_, values are sent when they change. Those that change sooner than this after the last sending
   wait for the first change that comes later, and go together with it.

See [Event Handlers](https://github.com/qtoggle/qtoggleserver/wiki/Event-Handlers) for more about filters. They only
matter with a _Minimum Period_.
