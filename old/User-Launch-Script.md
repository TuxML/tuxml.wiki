# USER LAUNCH SCRIPT

To run the tutorial's script, do the following step

We need 2 script that you can found on the GitHub (crash-test branch)
* scriptBootKernel.sh
* init

You need to clear all the docker container, to do that run : 
    "docker container ps"

![docker_container_ls](https://user-images.githubusercontent.com/39120318/48430105-d0c83280-e76e-11e8-9450-68be3513a191.png)

This command will show you all the docker container which is running on your computer, to stop them:
   "docker stop CONTAINER_ID"

![docker_stop](https://user-images.githubusercontent.com/39120318/48430141-e2a9d580-e76e-11e8-8086-96f71566bc62.png)

We are going to need 2 terminal : 
* One on your machine in the repository where you have scriptBootKernel.sh and init (A)
* And one on the docker container (B), to start the docker container, do:
   "docker run -it tuxml/tuxml:dev"

Now we are in the docker container, but as you can see, there aren't scriptBootKernel.sh and init, it's totally normal, we didn't put them in the container, so we need to add them manually, do with (A)
   "docker cp scriptBootKernel.sh CONTAINER_ID:/"
   "docker cp init CONTAINER_ID:/"

You can find the CONTAINER_ID with "docker container ps", it's the first column

Normally, if on (B) you run "ls" you must see scriptBootKernel.sh and init

![docker_ls](https://user-images.githubusercontent.com/39120318/48431073-1ab21800-e771-11e8-82eb-d710f9e761d8.png)

You also need to authorize the execution of scriptBootKernel.sh, so run 
   "chmod u+x scriptBootKernel.sh"

Now you can start the script with:
   "./scriptBootKernel.sh" 

Twice, you will need to write "Y" in the terminal to download the libraries.
Let the script continue ! 



At one moment, a window will open, you need to configurate busybox

![busybox](https://user-images.githubusercontent.com/39120318/48432140-d8d6a100-e773-11e8-826d-13a089bcfea0.png)

Press Enter

![busybox](https://user-images.githubusercontent.com/39120318/48431612-62856f00-e772-11e8-9784-e22db978c420.png)

Use arrow and go into Build Options

![busyboxbuild](https://user-images.githubusercontent.com/39120318/48431864-138c0980-e773-11e8-8c6a-84fa558a277e.png)

Press 'y' to activate the option "Build Busybox as a static binary (no shared libs)
Now you need to have 

![busyboxopt](https://user-images.githubusercontent.com/39120318/48431980-6665c100-e773-11e8-9b47-1f47e6e03b90.png)

Exit three time and save your new configuration

Let the script continue, you don't have to do anything, the script is going to do the rest.