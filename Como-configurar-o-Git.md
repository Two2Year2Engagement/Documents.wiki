
# Using git bash with github tutorial:
##### Step 1: check if there is any ssh key already instaled.

`ls -al ~/.ssh`
#####  Step 2: Generate a new SSH key

`ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

`Enter file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]`

`Enter passphrase (empty for no passphrase): [Type a passphrase]`

`Enter same passphrase again: [Type passphrase again]`

`Your identification has been saved in /Users/you/.ssh/id_rsa.`

`Your public key has been saved in /Users/you/.ssh/id_rsa.pub.`

`The key fingerprint is:`

`01:0f:f4:3b:ca:85:d6:17:a1:7d:f0:68:9d:f0:a2:db your_email@example.com`


##### Step 3: Add your key to the ssh-agent

`cd ~/.ssh`

`eval $(ssh-agent)`

`ssh-add ~/.ssh/id_rsa`

##### Step 4:

`clip < ~/.ssh/id_rsa.pub`

`Copies the contents of the id_rsa.pub file to your clipboard`
##### Step 5: Test connection

`ssh -T git@github.com`

##### Step 6: Add SSH key into your repositorie

`Go to Settigns`

`Deploy Key`

`Paste the SSH key on the text field, and "Add Key".`

##### References:

[GitHub tutorial for SSH Keys](https://help.github.com/articles/generating-ssh-keys/ )(07/2015)

[StackOverFlow how to conect to agent SSH](http://stackoverflow.com/questions/17846529/could-not-open-a-connection-to-your-authentication-agent) (07/2015)


##### Como configurar o Meld como o programa para fazer o diff:
[Downloading and Installing Meld in Ubuntu](http://www.wiredforcode.com/blog/2011/06/04/git-with-meld-diff-viewer-on-ubuntu/) 