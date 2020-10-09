* Example for OCA field-service migration of fieldservice_geoengine module from 12.0 to 13.0

* git clone https://github.com/OCA/field-service -b 13.0
* git remote add ursais https://github.com/ursais/field-service
* origin OCA
* ursais ursais
* (START HERE IF you have a field-service folder for)
* git checkout -b 13.0-mig-fieldservice_geoengine
* git format-patch --keep-subject --stdout origin/13.0..origin/12.0 -- fieldservice_geoengine | git am -3 --keep
* pre-commit run -a
* #(ignore pylint errors at this stage)
* git add -A
* git commit -m "[IMP] $MODULE: black, isort, prettier"  --no-verify
* (This grep command will show you some of the basic things you need to change)
* grep -nri 'oldname\|sudo([^\)]\+)\|api.multi\|api.returns\|api.one\|api.cr\|api.model_cr\|12.0\|compute=' fieldservice_geoengine
* ===================================================================
* starting migration module code
* git diff
* git add .
* git commit -m "[13.0] fieldservice_geoengine: Migration to 13.0"
* ===================================================================
* Squash commits example:
* Git rebase -i <imp sha code>
* while in new file replace pick with s
* And ctrl-x then Y to save(if using nano editor)
* Then comment out all commits and change last one to [13.0] fieldservice_geoengine: Migration to 13.0

* Handy git commands for mess ups:
* git remote rm <branch name>
* git rebase --abort
* git reset --hard
