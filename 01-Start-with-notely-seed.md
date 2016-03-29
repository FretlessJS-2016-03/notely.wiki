# Notely-seed

## Clone the [notely-seed](https://github.com/FretlessJS-2016-03/notely-seed) project

```shell
$ git clone git@github.com:FretlessJS-2016-03/notely-seed.git notely
$ cd notely
```

## Remove its `.git` history, and initialize your own git repository

```shell
$ rm -rf ./.git
$ git init
$ git add .
$ git commit -m "Initial commit using notely-seed"
```

## Create a GitHub repo

Create a new repository in your GitHub account. Follow the instructions to add this repo as a remote for your local project, and push to that remote.

```shell
$ git remote add origin git@github.com:[YOUR GITHUB USERNAME]/notely.git
$ git push -u origin master
```

### [[Next: Setup|02 Setup]]
