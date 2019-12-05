## Change Frame Margins

Sample to change the frame margins via TypoScript constants:

```
plugin.bootstrap_package.settings.scss.frame-inner-spacing-scaling = (lg: 1, xl: 1.25)
```

## Change MenuProcessor settings e.g. for 

Sample to change the MenuProcessor configuration via TypoScript setup:

```
[page["uid"] == 1]
tt_content.menu_card_dir.dataProcessing.20.maxItems = 4
[GLOBAL]
```

* [More options](https://docs.typo3.org/m/typo3/reference-typoscript/master/en-us/ContentObjects/Hmenu/Index.html)
* [Valid options](https://github.com/TYPO3/TYPO3.CMS/blob/master/typo3/sysext/frontend/Classes/DataProcessing/MenuProcessor.php#L88)