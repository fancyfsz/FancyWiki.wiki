git config --global pull.ff true<br>
This is the default behaviour. Pull is fast-forwarded if possible, otherwise it's merged.

git config --global pull.ff false<br>
Pull is never fast-forwarded, and a merge is always created.

git config --global pull.ff only<br>
Pull is fast-forwarded if possible, otherwise operation is aborted with an error message.