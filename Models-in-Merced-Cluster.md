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
help data scratch
```
In order to execute jobs, the cluster uses a workload manager called [Slurm](https://slurm.schedmd.com/)

5. Run a test job in the cluster using one of the files under the help section, in this case: projectile.exe

```sh

$ vim projectile.exe
```
Looking at the #SBATCH scripts, the following is what is standard usage for running tasks in the cluster. Any more, and there could be issues such as potentially getting your account revoked.

```sh
 #SBATCH --nodes=1
 #SBATCH --ntasks=1
 #SBATCH --cpus-per-task=1
 #SBATCH --mem-per-cpu=1G
 #
 #SBATCH --partition fast.q 
 #SBATCH --time=0-00:15:00     # 0days 15 minutes
 #
 #SBATCH --output=myjob_%j.stdout
 #
 #SBATCH --job-name=test
 #SBATCH --export=ALL
```
6. After analyzing the code, you can run it via these commands on the termninal:

```sh

$ cp ~/help/projectile.exe ~/
$ cp ~/help/sample.sub ~/
```

7. Setup Modules for your environment:

* module avail - lists all modules
* module_load <mod_name> - loads the environment based on <mod_name>
* module list - provides a list of all modules currently loaded into the user environment. 
* module unload <mod_name> - unloads the environment corresponding to <mod_name>.
* module swap <mod_1> <mod_2> - unloads the environment corresponding to <mod_1> and loads that corresponding to <mod_2>.
