In this tutorial, we'll go over the syntax of experiment group files and generate an example experiment group.

First, navigate into `jobs/` and open up `test.py`. Here are its contents:

```
import os

from maverick_create import make_exps
from support import my_range, item_generator


exp_group = os.path.basename(__file__).split('.')[-2] # name of current file

# Define hyperparameters!

args = {'-exp-id': my_range(start=0, end=100),
        '-use-pretrained': item_generator([True, False]),
        '-nb-epoch': item_generator(range(50)),
}

# Create maverick job files!

make_exps(exp_group, args, num_exps=2)
```

This file will generate maverick job files that can be run with `sbatch`. Let's examine what's going on here line by line:

```
exp_group = os.path.basename(__file__).split('.')[-2] # name of current file
```

Here we are getting the basename of this file. This string will be used later to as the name for this experiment  group. You can use whatever name for an experiment group you want, but it's easy to just use the name of the file.

```
# Define hyperparameters!

args = {'-exp-id': my_range(start=0, end=100),
        '-use-pretrained': item_generator([True, False]),
        '-nb-epoch': item_generator(range(50)),
}
```

Here we are defining what hyperparameter ranges we would like to test. Each hyperparameter range we specify corresponds to a hyperparameter we would like to search over. The key of each element in this dict must correspond to a hyperparameter command line argument `train.py` takes and the values must be generators.

- `exp-id` is the experiment id. Here the ID of each experiment is simply an incrementing integer.
- `-use-pretrained` specifies whether or not we want to use pretrained weights to initialize our model. `item_generator()` is a generator which yields a random element from the collection you pass it.
- `-nb-epoch` refers to the number of epochs we want to train our model for. `item_generator()` will yield a random number from 0 to 50 to use.

The last step is to create the actual maverick job files! For this, we make the following call to `make_exps()`:

```
# Create maverick job files!

make_exps(exp_group, args, num_exps=2)
```

Here we pass in the experiment group name, hyperparameter dict, and the number of experiment job files we want to create. What `make_exps()` does is it samples from each of the hyperparameter ranges in `args` and creates a maverick job file with those hyperparameter values. It does this `num_exps` times.

If you are satisfied with this setup, then run the following command to generate the job files:

```
$ ipython test.py
```

Note you need to use `ipython` because `maverick_create.py` depends on it.