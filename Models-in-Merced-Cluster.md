We are going to be looking at the Merced Cluster implementing the user Manual. For more information, check the [Merced Cluster User Manual](http://hpcwiki.ucmerced.edu/knowledgebase/merced-cluster-user-manual/)

1. Request an account [here](http://hpcwiki.ucmerced.edu/knowledgebase/getting-a-merced-account) for access to the cluster
2. Access the UC Merced VPN via Cisco Anyconnect, 

[Windows Setting up](https://ucmerced.service-now.com/kb_view.do?sysparm_article=KB0010636) \
[Windows Connecting](https://ucmerced.service-now.com/kb_view.do?sysparm_article=KB0010500) \
[Linux Setting up](https://ucmerced.service-now.com/kb_view.do?sysparm_article=KB0010634) \
[Linux Connecting](https://ucmerced.service-now.com/kb_view.do?sysparm_article=KB0010499)

3. Using a Linux terminal:
```sh

$ ssh <username>@merced.ucmerced.edu   
```
4. Once logged in, check to see what content is available.

```sh

$ ls
```
In order to execute jobs, the cluster uses a workload manager called [Slurm](https://slurm.schedmd.com/)

5. Ensure that the sierra-pywr repository is cloned in the home directory 

```sh

$ git clone https://github.com/vicelab/sierra-pywr.git
```

6. Using one of the provided modules from the cluster (Conda), create an environment, activate it, and install requirements

```sh

$ conda create --name myenv
$ conda activate myenv
$ cd sierra-pywr
$ pip3 install -r requirements.txt
```

7. open the data folder that comes with your user and copy the data from box over to the cluster and make an environment variable and set it to the data directory and make sure to name it "SIERRA_DATA_PATH" (the data path could also be automated in the script to ensure that the proper variable is being called on) Afterwards you can copy over your data from your local data path to remote. This can be done using the scp command as demonstrated below, or you can use a file management client such as [filezilla](https://filezilla-project.org/download.php) for Linux, or [winSCP](https://winscp.net/eng/download.php) for Windows.

```sh
$ cd data
$ export SIERRA_DATA_PATH="/home/<username>/data"
$ scp -r <username>@merced.ucnmerced.edu:~/path/to/remote/data/folder ~/path/to/data/folder  
```

8. After the setup is complete, we can begin to create a batch script. Depending on the editor you want to use is up to you, whether it be Vim, Nano, Emacs, Atom, etc. Make sure that the file type has the following syntax:

```sh
$ touch hpc.<file_name>.bat
$ vim hpc.<file_name>.bat
```

Looking at the #SBATCH scripts, the following is what is standard usage for running tasks in the cluster. Any more, and there could be issues such as potentially getting your account revoked.

```sh
 #SBATCH --nodes=1
 #SBATCH --ntasks=1
 #SBATCH --cpus-per-task=1
 #SBATCH --mem-per-cpu=1G
 #SBATCH --partition fast.q 
 #SBATCH --time=0-00:15:00     # 0days 15 minutes
 #SBATCH --output=myjob_%j.stdout
 #SBATCH --job-name=test
 #SBATCH --export=ALL
```

If there are any necessary modules that are needed for running the model, the following commands allow for setup of Modules for your environment:

* module avail - lists all modules
* module_load <mod_name> - loads the environment based on <mod_name>
* module list - provides a list of all modules currently loaded into the user environment. 
* module unload <mod_name> - unloads the environment corresponding to <mod_name>.
* module swap <mod_1> <mod_2> - unloads the environment corresponding to <mod_1> and loads that corresponding to <mod_2>.

If there is still confusion as to how to make a Batch script to send out to SLURM, the following is an example of what we use to run the Stanislaus basin

```sh

#! /bin/bash -l

#SBATCH -J sierra-pywr
#SBATCH -o sierra-pywr.out
#SBATCH -e sierra-pywr.error
#SBATCH -n 1
#SBATCH -p full.q
#SBATCH -t 01:00:00

conda activate myenv

export SIERRA_DATA_PATH="/home/<username>/data"

cd sierra-pywr

python main.py -b stanislaus -sc gcms -mp joblib -c 20 -p
```

9. In order to submit your job, just simply type in the following command below.

```sh

$ sbatch hpc.<file_name>.bat
```

10. Once you finished writing your script, you can submit it, and depending on the amount of time that you put to run your script, you can check to see if there was an output from the model using ll, you can also see where in the cluster the model ran using squeue.

```sh

$ squeue
$ ll
```