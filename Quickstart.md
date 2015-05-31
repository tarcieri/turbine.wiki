This is a short tutorial designed to help you quickly get Turbine set up on your computer and assist you in writing your first stream processing job.

## Step 1: Clone Repo

Begin by cloning the Turbine repo from GitHub:

```
$ git clone https://github.com/tarcieri/turbine.git
Cloning into 'turbine'...
remote: Counting objects: 425, done.
remote: Compressing objects: 100% (85/85), done.
remote: Total 425 (delta 40), reused 0 (delta 0), pack-reused 336
Receiving objects: 100% (425/425), 68.91 KiB | 0 bytes/s, done.
Resolving deltas: 100% (179/179), done.
Checking connectivity... done
$ cd turbine
```

## Step 2: Bundle!

```
$ bundle
Updating git://github.com/bsm/poseidon_cluster.git
Fetching gem metadata from https://rubygems.org/.........
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
Resolving dependencies....
[And then a miracle happens...]
```

## Step 3: Install [[Kafka and Zookeeper]]

**NOTE:** the rake tasks to install Kafka and Zookeeper are bundled as part of Turbine and usable within your own project! Please see the [[Rake Tasks]] section on how to reuse this functionality in your own project.