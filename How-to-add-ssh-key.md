`ssh-keygen -t ed25519 -C "youremail"`

`eval "$(ssh-agent -s)"`

```
# append content below on ~/.ssh/config
Host gitHub.com
	AddKeysToAgent yes
	UseKeychain yes
	IdentityFile ~/.ssh/id_ed25519
```

`ssh-add --apple-use-keychain ~/.ssh/id_ed25519` or `ssh-add -K ~/.ssh/id_ed25519`(prior to Monterey (12.0))

`pbcopy < ~/.ssh/id_ed25519.pub`

For more details, please reference https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent