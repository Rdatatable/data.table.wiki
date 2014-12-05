If you encounter an issue with `data.table`, please [submit a bug report](https://github.com/Rdatatable/data.table/issues/new). But before that, please take a few moments of your time to go through these instructions carefully and follow them while filing your bug report. Thank you :-).

## Check list before filing an issue:

1. Have a look at the **[data.table FAQ](https://github.com/Rdatatable/data.table/wiki/vignettes/datatable-faq.pdf)**. The issue you are running into is likely to be documented there, if it was indeed frequently asked.
2. Make sure to test your code against the current dev version on github as well to ensure the issue still exists. Or look at the **[README.md](https://github.com/Rdatatable/data.table/blob/master/README.md)** file. Probably we were aware of the issue or someone else reported it and we have already fixed it.
3. Even if your issue is not listed in the README.md file, please test your code on the **latest version from Github** to ensure that the problem still exists. Installation instructions can be found **[here](https://github.com/Rdatatable/data.table/wiki/Installation)**.
4. The problem still exists? We'd really appreciate if you could **look through** the [existing tickets](https://github.com/Rdatatable/data.table/issues?state=open) (use the [search](https://github.com/Rdatatable/data.table/search?q=&ref=cmdform&type=Issues)) to check if the issue has already been reported. It's much easier for you to look for duplicates on that one issue, rather than us having to check for all reported issues!

## What should the report contain?

Please make sure that your bug reports provide answers to these questions for sure. Any additional information is most definitely welcome!

1. Please read the **[github flavoured markdown](https://help.github.com/articles/github-flavored-markdown/)** page on formatting your code, if you are not already aware of it.
2. A **minimal reproducible** example of the issue must be provided -- should be possible in *most cases*.
3. Please **do not** add `>` in your code -- makes it difficult to copy/paste your code.
4. What is the intended behaviour? And what do you get instead? Please show the output code wherever applicable - use "#" to comment the output parts so that we can copy/paste the code without any issues. 
5. If you encounter an issue with `fread`, provide the output by running with the option `verbose=TRUE`. Also, provide an external link to the **minimal reproducible file**, and use that file name in your code. It'd also be great if you don't delete the link anytime soon, as we may not be able to get to your issue immediately.
6. If the issue happens when loading another package, or the issue is when using data.table with another package, please add the package name and it's version as well. And if the package has a non-straightforward installation procedure, please list it as well.
7. What is your R version, and data.table version? Better to post the `sessionInfo()` output. Again, please comment the output with "#", and remove the ">".

Thank you very much!

<!-- **TO VERIFY THAT YOU'VE READ THIS** you also need to add the phrase "I love cookies" somewhere in the ticket -- yes, I'm serious. -->