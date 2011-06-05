Cron-style daemons are great ways to setup daemons that performs tasks
at specified times/intervals. It is by no means a replacement for the
standard \*nix cron utility, but works great none the less.

Dependencies
============

The scheduler used is the amazing
[[rufus-scheduler|https://github.com/jmettraux/rufus-scheduler]] gem.
The Gemfile takes care of the dependency.

Usage
=====

Unlike most other daemons, the scheduler is configured programatically
be editing the generated `libexec/<name>\_daemon.rb` file.

The generated file contains ample and up to date examples on how to
defined tasks.
