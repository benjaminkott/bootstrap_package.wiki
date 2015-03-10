The less parser checks on render if there are typoscript less variables set and overrides the variables in the less code. In some cases it is usefull to disable that behaviour, when you only want to work with the less files itself for example. The easiest way to achieve this is to simply unset the automaticly loaded and predefined variables that comes with the bootstrap package.

Unset the variables for the less parser in your constants:
`
plugin.bootstrap_package.settings.less >
`