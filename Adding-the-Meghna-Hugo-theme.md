> When you first don't succeed, read the manual or Google it

The following is a revision of the Meghna install guide found [here](http://demo.themefisher.com/meghna-hugo/en/blog/installation/).

# Adding a theme as a Git submodule

The following command will make the Meghna-Hugo theme a Git submodule of our repository. The files will be cloned into the themes\meghna-hugo directory from where we will copy those into the root folder of our web site.

![Git Submodule Command](https://res.cloudinary.com/yellowfire/image/upload/v1580560523/MPAshworth/00-Add_Git_Submodule_Command.png)

Here is the output of the command

![Git Submodule Output](https://res.cloudinary.com/yellowfire/image/upload/v1580560525/MPAshworth/00-Add_Git_Submodule.png)

# Add the theme resources to the site

To apply the theme, the theme resources need to be copied from the *exampleSite* folder located in themes\meghna-hugo\exampleSite to the root of the *mpashworth* site, effectively overwriting the content, data, i18n, static and config.toml.

![Applying the theme](https://res.cloudinary.com/yellowfire/image/upload/v1580560524/MPAshworth/00-Applying_Theme.png)

# Run Hugo

Running Hugo with the new theme and content applied should render now instead of a blank page seen thus far.

> hugo server -D

![Site With New Theme](https://res.cloudinary.com/yellowfire/image/upload/v1580560921/MPAshworth/00-After_Applying_Theme.png)
