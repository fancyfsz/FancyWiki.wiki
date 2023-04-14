`ssh-keygen -t ed25519 -C "youremail"`

`eval "$(ssh-agent -s)"`

`ssh-add --apple-use-keychain ~/.ssh/id_ed25519` or `ssh-add -K ~/.ssh/id_ed25519`

`pbcopy < ~/.ssh/id_ed25519.pub`