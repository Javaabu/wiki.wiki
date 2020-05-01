1. `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
1. `eval $(ssh-agent -s)`
1. `ssh-add ~/.ssh/id_rsa`
1. Add the SSH keys to the GitHub account (hint: use xclip to copy the public key `cat ~/.ssh/id_rsa.pub | xclip -i`)

More info https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/