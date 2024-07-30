## Software Tools

TODO summarize discussion about tools here https://github.com/Rdatatable/data.table/pull/6199#issuecomment-2258795350 and add details about what software tools were used by the various translation teams, to make it easier to generate the translated files.

TODO is it possible to join forces with base R's weblate? https://contributor.r-project.org/translations/

Please check https://contributor.r-project.org/translations/Conventions_for_Languages/#languages-and-contributions to see if your language already has translation guidelines in base R.

## Teams

* Collective: https://github.com/orgs/Rdatatable/teams/translators (all translators; mention with `@Rdatatable/translators`)
* Language-specific: https://github.com/orgs/Rdatatable/teams/translators/teams (mention with `@Rdatatable/<Language>`, for e.g. `@Rdatatable/French`)

Translating vignettes, messages, etc., from English to another language makes one a 'Translator'.
 
Translators are encouraged to offer feedback on the quality and user-friendliness of English-language messages as well. 
They don't necessarily have to understand any `data.table` internals, though of course familiarity with the package will help lead to higher-quality translations.

The Translation Manager should be more familiar with `data.table` internals, and will need to understand the basics of `gettext()` and its interface through R, including possibly through the `potools` package.


