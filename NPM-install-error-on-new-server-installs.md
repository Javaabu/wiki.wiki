# error:03000086:digital envelope routines::initialization error
Any project we have created in the past year will face an NPM error when installed on a server with Node v18.

You'll get this error: `error:03000086:digital envelope routines::initialization error`

Quick fix is to run this command before you run npm commands

`export NODE_OPTIONS=--openssl-legacy-provider`

This is a webpack issue so upgrading it to the new version would solve this.