## Summary

Here we will go through the steps of setting the host component up in Platform Designer and wiring it up to the top level design in the project.

## Building the project

### Initial setup

We will use a copy of the `ghrd_barebones_template` that we created over [here](https://github.com/zangman/de10-nano/wiki/Simple-Hardware-Adder:-Initial-Project-Setup#create-a-backup-of-this-project). If you don't have it, follow the steps as shown on [this page](https://github.com/zangman/de10-nano/wiki/Simple-Hardware-Adder:-Initial-Project-Setup) to have a clean initial project to start with.

Make a copy of the template first:

```bash
cd $DEWD
cp -r ghrd_barebones_template ghrd_sdram_stage1
```

Now fire up Quartus and open the new project. First thing to do is open up Platform Designer, this can be done by going to `Tools > Platform designer` and open `soc_system.qsys`.

You should see something similar to this:

![](images/stage1_pd1.png)

Right click on `hps_0` and select `Edit...`. Make sure the options are as shown in the screenshot below:

![](images/stage1_pd2.png)

