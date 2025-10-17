# Zsh (shell of choice)

The only terminal shell which doesn't have vowels. Yes, tcsh and ksh are TOTALLY not shells. /s

Reasons I use it: POSIX, rich plugin ecosystem. Uses zgenom. The reason I don't use zinit (or anything else) is because I find them too complicated, but you can try. ;)

## Configuration Tips

- Separate your zsh files. Envvars belong in .zshenv, $PATH shenanigans belong in .zprofile, and other things should go in .zshrc.
- Starship is amazing, especially if you have a transient prompt engine. Don't delete TRANSIENT_PROMPT_*
- The order in which I have to load the plugins is extremely delicate. DO NOT TOUCH.
