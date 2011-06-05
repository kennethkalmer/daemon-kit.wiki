Daemon-kit has a strong biased towards using EventMachine in your daemon
processes, especially where network IO is involved.

The bundled [[XMPP]], [[AMQP]] and [[Cron]] generators all leverage the
availability of the reactor to provide fast and reliable operations.
