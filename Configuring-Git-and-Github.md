Git can be a little confusing to set up at first, but once you have it up and going it's great.  It's also a very popular tool, so it's a great thing to learn for the corporate world as well.

### Generating an SSH Authentication Key

**Step 1**  
Run `ssh-keygen`.  Press enter at all of the prompts.  See notes for information regarding the passphrase.  
![Generating an SSH key](https://github.com/UMBC-CMSC345/General/wiki/images/generate-key.png)

You should find the following files in your *~/.ssh* directory.
![SSH keygen results](https://github.com/UMBC-CMSC345/General/wiki/images/keygen-results.png)

**Step 2**
To be continued.

### Notes

1.  You can choose to use a passphrase if you'd like, but I recommend not entering one for this -- otherwise, every time you push to the Git repository you'll need to enter in the passphrase.  You can fix that by following [these](http://help.github.com/ssh-key-passphrases/) directions, but I recommend against it for the purposes of this class.  Just easier.  