Daemon-kit generators are provided to help you bootstrap common daemons
quickly. We provide the following generators out the box:

* [[XMPP]] bot (evented)
* [[AMQP]] client (evented)
* Nanite agent
* [[Cron-style|Cron]] daemon
* [[ruote|Ruote]] remote participants

You select the generator by providing the `-i` flag to the `daemon-kit`
command, for example:

  $ daemon-kit -i xmpp my\_daemon

