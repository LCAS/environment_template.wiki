TLDR:
```sh
git merge origin/v1.0.2 --allow-unrelated-histories -X theirs
```

# Instructions
This is a simple process. To keep the process simple, it is advised to upgrade your system in as freshly cloned workspace. In our example we will be upgrading the `LCAS/riseholme_park_farm_environments` branch named `riseholme_park_farm_walled_garden`. Substitute these for your own details.

## 1. Create your fresh workspace:
Create a fresh clone of your repository and add a remote referencing the `LCAS/environment_template`

```sh
git clone git@github.com:LCAS/riseholme_park_farm_environments.git
cd riseholme_park_farm_environments
```

Now prepare the two branches for us to merge.
```sh
git remote add lcas git@github.com:LCAS/environment_template.git
git fetch lcas
git checkout lcas/v1.0.2
git switch -c v1.0.2
git checkout riseholme_park_farm_walled_garden
```

Because the environment_template system utilises templates, standard git merges are incompatible. When a template is instantiated, it's git history begins anew. This means we cannot merge directly as the two branches have different histories. Merge with the argument of `--allow-unrelated-histories` to circumvent this.

To highlight all of the changes made to main from the point of instantiation. You can identify the changes first if you with by running (optional):
```sh
git merge v1.0.2 --allow-unrelated-histories
git status
git merge --abort
```

To complete the merge safely and simply, you should run:
```sh
git merge v1.0.2 --allow-unrelated-histories -X theirs
```