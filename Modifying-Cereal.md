After cloning autobonai/openpilot, youll default to the master branch.
You then need to edit .gitmodules and adjust cereal to point to autobonai/cereal.

Then you will do `git submodule update --init --recursive`

Go into cereal and `git status` you will be on a deattached head ("HEAD detached at 68fdf28")

If you want to make changes to cereal, do git checkout master inside the cereal repo
