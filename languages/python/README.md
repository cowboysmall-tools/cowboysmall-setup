# Python

## Maintenance

Remove *.pyc files and __pycache__ directories recursively in the src directory:

```zsh

> find src | grep -E "(__pycache__|\.pyc$)" | xargs rm -rf

```
