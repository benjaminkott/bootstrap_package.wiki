GridElements is not by default compatible with the bootstrap_package. 
However here is some TypoScript Magic to correct the behaviour.

## TypoScript Setup

```
#############################
#### GRIDELEMENTS: SETUP ####
#############################
lib.gridelements.defaultGridSetup {
    columns {
        default {
            renderObj = COA
            renderObj {
                20 =< tt_content
            }
        }
    }
}

#############################
#### CTYPE: GRIDELEMENTS ####
#############################
plugin.tx_gridelements_pi1 >
tt_content.gridelements_pi1 >
tt_content.gridelements_pi1 = FLUIDTEMPLATE
tt_content.gridelements_pi1 {

    ################
    ### TEMPLATE ###
    ################
    templateName = GridElements
    templateRootPaths {
        0 = EXT:bootstrap_package/Resources/Private/Templates/ContentElements/
        10 = {$plugin.bootstrap_package_contentelements.view.templateRootPath}
    }
    partialRootPaths {
        0 = EXT:bootstrap_package/Resources/Private/Partials/ContentElements/
        10 = {$plugin.bootstrap_package_contentelements.view.partialRootPath}
    }
    layoutRootPaths {
        0 = EXT:bootstrap_package/Resources/Private/Layouts/ContentElements/
        10 = {$plugin.bootstrap_package_contentelements.view.layoutRootPath}
    }

    #################
    ### VARIABLES ###
    #################
    variables {
        content = USER
        content {
            userFunc = GridElementsTeam\Gridelements\Plugin\Gridelements->main
            setup {
                default < lib.gridelements.defaultGridSetup
            }
        }
    }

}

############################
#### GRIDELEMENTS: VIEW ####
############################
tt_content.gridelements_view < tt_content.gridelements_pi1
```

## Example Configuration for Record UID-3 ##
```
tt_content.gridelements_pi1.variables.content.setup {
    3 < lib.gridelements.defaultGridSetup
    3 {
        columns {
            10 < .default
            10.wrap = <div class="col-md-6">|</div>
            20 < .default
            20.wrap = <div class="col-md-6">|</div>
        }
        wrap = <div class="row">|</div>
    }
}
```


## Content Element Template (GridElements.html)

```
<f:layout name="Default"/>
<f:section name="Header">
    <f:render partial="Header/All" arguments="{_all}" />
</f:section>
<f:section name="Main">

    {content -> f:format.raw()}

</f:section>
```