This is one way to update required packages when we find dependabot issues, this is a quick guide that covers how to do this on Windows, though there are different ways to accomplish this. This example does not cover updating platform specific packages but it's generally the same process, just need to make the changes in the relevant requirements.txt file.

Example: Using Windows, we will update gitpython from 3.1.31 to 3.1.41

Go to `o3de\python`


```
pip download gitpython==3.1.41
```

You will see output such as:

```
Collecting gitpython==3.1.41
  Using cached GitPython-3.1.41-py3-none-any.whl (196 kB)
Collecting gitdb<5,>=4.0.1
  Using cached gitdb-4.0.12-py3-none-any.whl (62 kB)
Collecting smmap<6,>=3.0.1
  Using cached smmap-5.0.2-py3-none-any.whl (24 kB)
Saved g:\o3de\python\gitpython-3.1.41-py3-none-any.whl
Saved g:\o3de\python\gitdb-4.0.12-py3-none-any.whl
Saved g:\o3de\python\smmap-5.0.2-py3-none-any.whl
Successfully downloaded gitpython gitdb smmap
```

Then we will run the command to generate the SHA

```
CertUtil -hashfile GitPython-3.1.41-py3-none-any.whl SHA256
```

And it should output:

```
SHA256 hash of GitPython-3.1.41-py3-none-any.whl:
c36b6634d069b3f719610175020a9aed919421c87552185b085e04fbbdb10b7c
CertUtil: -hashfile command completed successfully.
```

We can then edit the `requirements.txt` file and locate `gitpython=3.1.31`

```
gitpython==3.1.31 \
    --hash=sha256:769c2d83e13f5d938b7688479da374c4e3d49f71549aaf462b646db9602ea6f8 \
    --hash=sha256:cd455b0000615c60e286208ba540271af9fe531fa6a87cc590a7298785ab2882 \
    # via -r requirements.in
```

We will replace this with the new version and hash


```
gitpython==3.1.41 \
    --hash=sha256:c36b6634d069b3f719610175020a9aed919421c87552185b085e04fbbdb10b7c
```

We can then test whether the packages download correctly with:

```
pip download -r requirements.txt
```
Which should result in an output such as:

```
 pip download -r requirements.txt
Collecting atomicwrites==1.4.1
  Using cached atomicwrites-1.4.1.tar.gz (14 kB)
  Preparing metadata (setup.py) ... done
Collecting attrs==20.1.0
  Using cached attrs-20.1.0-py2.py3-none-any.whl (49 kB)
Collecting boto3==1.20.44
  Using cached boto3-1.20.44-py3-none-any.whl (131 kB)
Collecting botocore==1.23.44
  Using cached botocore-1.23.44-py3-none-any.whl (8.5 MB)
Collecting certifi==2024.07.04
  Using cached certifi-2024.7.4-py3-none-any.whl (162 kB)
Collecting chardet==3.0.4
  Using cached chardet-3.0.4-py2.py3-none-any.whl (133 kB)
Collecting charset-normalizer==2.0.10
  Using cached charset_normalizer-2.0.10-py3-none-any.whl (39 kB)
Collecting colorama==0.4.3
  Using cached colorama-0.4.3-py2.py3-none-any.whl (15 kB)
Collecting docutils==0.15.2
  Using cached docutils-0.15.2-py3-none-any.whl (547 kB)
Collecting easyprocess==0.2.8
  Using cached EasyProcess-0.2.8-py2.py3-none-any.whl (10 kB)
Collecting exceptiongroup==1.0.4
  Using cached exceptiongroup-1.0.4-py3-none-any.whl (14 kB)
Collecting gitdb==4.0.10
  Using cached gitdb-4.0.10-py3-none-any.whl (62 kB)
Collecting smmap==5.0.0
  Using cached smmap-5.0.0-py3-none-any.whl (24 kB)
Collecting gitpython==3.1.41
  File was already downloaded g:\o3de\lsemp3d\o3de\python\GitPython-3.1.41-py3-none-any.whl
Collecting idna==2.9
  Using cached idna-2.9-py2.py3-none-any.whl (58 kB)
Collecting imageio==2.8.0
  Using cached imageio-2.8.0-py3-none-any.whl (3.3 MB)
Collecting importlib-metadata==1.6.1
  Using cached importlib_metadata-1.6.1-py2.py3-none-any.whl (31 kB)
Collecting Jinja2==3.1.6
  Using cached jinja2-3.1.6-py3-none-any.whl (134 kB)
Collecting jmespath==0.9.5
  Using cached jmespath-0.9.5-py2.py3-none-any.whl (24 kB)
Collecting MarkupSafe==3.0.2
  Using cached MarkupSafe-3.0.2-cp310-cp310-win_amd64.whl (15 kB)
Collecting more-itertools==8.4.0
  Using cached more_itertools-8.4.0-py3-none-any.whl (43 kB)
Collecting numpy==1.23.0
  Using cached numpy-1.23.0-cp310-cp310-win_amd64.whl (14.6 MB)
Collecting packaging==20.4
  Using cached packaging-20.4-py2.py3-none-any.whl (37 kB)
Collecting pillow==10.3.0
  Using cached pillow-10.3.0-cp310-cp310-win_amd64.whl (2.5 MB)
Collecting pluggy==0.13.1
  Using cached pluggy-0.13.1-py2.py3-none-any.whl (18 kB)
Collecting progressbar2==3.53.1
  Using cached progressbar2-3.53.1-py2.py3-none-any.whl (25 kB)
Collecting psutil==5.9.8
  Using cached psutil-5.9.8-cp37-abi3-win_amd64.whl (255 kB)
Collecting pyparsing==2.4.7
  Using cached pyparsing-2.4.7-py2.py3-none-any.whl (67 kB)
Collecting pyscreenshot==0.6
  Using cached pyscreenshot-0.6-py2.py3-none-any.whl (23 kB)
Collecting pytest-mock==3.8.2
  Using cached pytest_mock-3.8.2-py3-none-any.whl (9.1 kB)
Collecting pytest-timeout==2.1.0
  Using cached pytest_timeout-2.1.0-py3-none-any.whl (12 kB)
Collecting pytest==7.2.0
  Using cached pytest-7.2.0-py3-none-any.whl (316 kB)
Collecting python-dateutil==2.8.1
  Using cached python_dateutil-2.8.1-py2.py3-none-any.whl (227 kB)
Collecting python-utils==2.5.6
  Using cached python_utils-2.5.6-py2.py3-none-any.whl (12 kB)
Collecting requests==2.31.0
  Using cached requests-2.31.0-py3-none-any.whl (62 kB)
Collecting s3transfer==0.5.0
  Using cached s3transfer-0.5.0-py3-none-any.whl (79 kB)
Collecting scipy==1.8.1
  Using cached scipy-1.8.1-cp310-cp310-win_amd64.whl (36.9 MB)
Collecting six==1.13.0
  Using cached six-1.13.0-py2.py3-none-any.whl (10 kB)
Collecting urllib3==1.26.9
  Using cached urllib3-1.26.9-py2.py3-none-any.whl (138 kB)
Collecting wcwidth==0.2.5
  Using cached wcwidth-0.2.5-py2.py3-none-any.whl (30 kB)
Collecting zipp==3.8.0
  Using cached zipp-3.8.0-py3-none-any.whl (5.4 kB)
Collecting tomli==2.0.1
  Using cached tomli-2.0.1-py3-none-any.whl (12 kB)
Collecting iniconfig==1.1.1
  Using cached iniconfig-1.1.1-py2.py3-none-any.whl (5.0 kB)
Collecting toml==0.10.2
  Using cached toml-0.10.2-py2.py3-none-any.whl (16 kB)
Collecting resolvelib==0.9.0
  Using cached resolvelib-0.9.0-py2.py3-none-any.whl (16 kB)
Collecting puremagic==1.28
  Using cached puremagic-1.28-py3-none-any.whl (43 kB)
Saved g:\o3de\python\atomicwrites-1.4.1.tar.gz
Saved g:\o3de\python\attrs-20.1.0-py2.py3-none-any.whl
Saved g:\o3de\python\boto3-1.20.44-py3-none-any.whl
Saved g:\o3de\python\botocore-1.23.44-py3-none-any.whl
Saved g:\o3de\python\certifi-2024.7.4-py3-none-any.whl
Saved g:\o3de\python\chardet-3.0.4-py2.py3-none-any.whl
Saved g:\o3de\python\charset_normalizer-2.0.10-py3-none-any.whl
Saved g:\o3de\python\colorama-0.4.3-py2.py3-none-any.whl
Saved g:\o3de\python\docutils-0.15.2-py3-none-any.whl
Saved g:\o3de\python\easyprocess-0.2.8-py2.py3-none-any.whl
Saved g:\o3de\python\exceptiongroup-1.0.4-py3-none-any.whl
Saved g:\o3de\python\gitdb-4.0.10-py3-none-any.whl
Saved g:\o3de\python\smmap-5.0.0-py3-none-any.whl
Saved g:\o3de\python\idna-2.9-py2.py3-none-any.whl
Saved g:\o3de\python\imageio-2.8.0-py3-none-any.whl
Saved g:\o3de\python\importlib_metadata-1.6.1-py2.py3-none-any.whl
Saved g:\o3de\python\jinja2-3.1.6-py3-none-any.whl
Saved g:\o3de\python\jmespath-0.9.5-py2.py3-none-any.whl
Saved g:\o3de\python\markupsafe-3.0.2-cp310-cp310-win_amd64.whl
Saved g:\o3de\python\more_itertools-8.4.0-py3-none-any.whl
Saved g:\o3de\python\numpy-1.23.0-cp310-cp310-win_amd64.whl
Saved g:\o3de\python\packaging-20.4-py2.py3-none-any.whl
Saved g:\o3de\python\pillow-10.3.0-cp310-cp310-win_amd64.whl
Saved g:\o3de\python\pluggy-0.13.1-py2.py3-none-any.whl
Saved g:\o3de\python\progressbar2-3.53.1-py2.py3-none-any.whl
Saved g:\o3de\python\psutil-5.9.8-cp37-abi3-win_amd64.whl
Saved g:\o3de\python\pyparsing-2.4.7-py2.py3-none-any.whl
Saved g:\o3de\python\pyscreenshot-0.6-py2.py3-none-any.whl
Saved g:\o3de\python\pytest_mock-3.8.2-py3-none-any.whl
Saved g:\o3de\python\pytest_timeout-2.1.0-py3-none-any.whl
Saved g:\o3de\python\pytest-7.2.0-py3-none-any.whl
Saved g:\o3de\python\python_dateutil-2.8.1-py2.py3-none-any.whl
Saved g:\o3de\python\python_utils-2.5.6-py2.py3-none-any.whl
Saved g:\o3de\python\requests-2.31.0-py3-none-any.whl
Saved g:\o3de\python\s3transfer-0.5.0-py3-none-any.whl
Saved g:\o3de\python\scipy-1.8.1-cp310-cp310-win_amd64.whl
Saved g:\o3de\python\six-1.13.0-py2.py3-none-any.whl
Saved g:\o3de\python\urllib3-1.26.9-py2.py3-none-any.whl
Saved g:\o3de\python\wcwidth-0.2.5-py2.py3-none-any.whl
Saved g:\o3de\python\zipp-3.8.0-py3-none-any.whl
Saved g:\o3de\python\tomli-2.0.1-py3-none-any.whl
Saved g:\o3de\python\iniconfig-1.1.1-py2.py3-none-any.whl
Saved g:\o3de\python\toml-0.10.2-py2.py3-none-any.whl
Saved g:\o3de\python\resolvelib-0.9.0-py2.py3-none-any.whl
Saved g:\o3de\python\puremagic-1.28-py3-none-any.whl
Successfully downloaded atomicwrites attrs boto3 botocore certifi chardet charset-normalizer colorama docutils easyprocess exceptiongroup gitdb smmap gitpython idna imageio importlib-metadata Jinja2 jmespath MarkupSafe more-itertools numpy packaging pillow pluggy progressbar2 psutil pyparsing pyscreenshot pytest-mock pytest-timeout pytest python-dateutil python-utils requests s3transfer scipy six urllib3 wcwidth zipp tomli iniconfig toml resolvelib puremagic
```

Create a branch for these changes

```
git checkout -b dependabot_fixes_gitpython_3_1_41
```

Add the requirements.txt file

```
git add requirements.txt
```

Commit your change

```
git commit -sm "Updated required packages to resolve dependabot issues"
```

Push your change

```
git push
```

Follow instructions to generate pull request for these changes.

In the pull request description make sure to include links to all the dependabot issues that are relevant to the package being updated, this will ensure they get closed when the pull request is merged.