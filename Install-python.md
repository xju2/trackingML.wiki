*  setup gcc in Cori
put following into `~/.bashrc.ext`
```bash
if [ "$NERSC_HOST" == "pdsf" ]
then
    # setup atlas env
    if [ -f /common/atlas/scripts/setupATLAS.sh ]; then
        . /common/atlas/scripts/setupATLAS.sh
    fi
elif [ "$NERSC_HOST" == "cori" ] || [ "$NERSC_HOST" == "edison" ]
then
    module load gcc/7.3.0
    module load cmake/3.8.2
    module load boost/1.63
else
    echo "Which Machine??"
fi
```
*  install conda (prefer to mini-conda)
```
wget https://repo.anaconda.com/miniconda/Miniconda2-latest-Linux-x86_64.sh
chmod +x Miniconda2-latest-Linux-x86_64.sh
./Miniconda2-latest-Linux-x86_64.sh
```
When installing miniconda, it is ok to leave the default installation directory. I suggest no to add the activate in to path. Assume miniconda is installed at $CONDADIR. Create a new environment following instructions [here](https://conda.io/docs/user-guide/tasks/manage-environments.html).
```
source $CONDADIR/bin/activate
conda create --name py3.6 python=3.6 numpy pandas matplotlib tqdm seaborn
source $CONDADIR/bin/activate py3.6
conda install -c conda-forge jupyterlab
conda install pytorch torchvision -c pytorch
```
*  install trackml lib
```
cd $MY-Empty-directory
git clone https://github.com/LAL/trackml-library.git
cd trackml-library
pip install --user .
```
*  checkout this package
```
git clone https://github.com/xju2/trackingML.git
git checkout -b v0.1.2 v0.1.2
git branch -l
```
*  setup jupyter-dev at Cori
```
https://jupyter-dev.nersc.gov/hub/login
```
A customized kernel can be installed by following instructions [here](http://www.nersc.gov/users/data-analytics/data-analytics-2/jupyter-and-rstudio/).
```
cd $HOME; mkdir -p .ipython/kernels/trackKernel/
```
put following to `.ipython/kernels/trackKernel/kernel.json`
```
{
    "display_name": "TrackPy3.6",
    "language": "python",
    "argv": [
        "/global/u1/x/xju/code/set_trackKernel.sh",
        "-f",
        "{connection_file}"
    ]
}
```
Remember to change `/global/u1/x/xju/code/set_trackKernel.sh` to your path.
Put following to `set_trackKernel.sh`
```
#!/bin/bash
module load gcc/7.3.0
module load cmake/3.8.2
source $HOME/miniconda3/bin/activate py3.6
export LD_LIBRARY_PATH=$HOME/miniconda3/envs/py3.6/lib:$LD_LIBRARY_PATH

python -m ipykernel_launcher $@
```