[audit_modlog](https://github.com/amici-ursi/ImagesOfNetwork/blob/master/images_of/entrypoints/audit_modlog.py) reviews the children's modlogs for moderator actions during the last `x` days. If it doesn't find an action for a moderator, then it lists that moderator as inactive. 

Options:

* `--history-days`: How many days back into the modlog to review. The default is 60 days. The max is 90.