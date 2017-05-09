## Tagging

**Tagging is not labelling a Repo. Docker tag command is just creating a copy of the image with another repository name.**
**If we really want to do version control for images, we should have the version in repository name and NOT rely on tag.**


HQSML-151665:Step1a pkrish00c$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
myimage2            latest              678b27035723        6 minutes ago       99.5 MB
myimage             latest              f13f0e49870b        12 minutes ago      99.5 MB
helloworld          latest              8a5b837c6ac4        14 minutes ago      99.5 MB
python              3.5-alpine          9691bd606b6d        7 days ago          89.3 MB

HQSML-151665:Step1a pkrish00c$ docker tag myimage myimage3 . 

**If image name used for tagging is new, it will create a copy of the image.**

HQSML-151665:Step1a pkrish00c$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
myimage2            latest              678b27035723        9 minutes ago       99.5 MB
myimage3            latest              f13f0e49870b        16 minutes ago      99.5 MB
myimage             latest              f13f0e49870b        16 minutes ago      99.5 MB
helloworld          latest              8a5b837c6ac4        17 minutes ago      99.5 MB
python              3.5-alpine          9691bd606b6d        7 days ago          89.3 MB

HQSML-151665:Step1a pkrish00c$ docker tag myimage2 helloworld

**If image name used for tagging is an exiting image name, it will still create a copy of the image.**
**But existing image will be gone.**

HQSML-151665:Step1a pkrish00c$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
helloworld          latest              678b27035723        10 minutes ago      99.5 MB
myimage2            latest              678b27035723        10 minutes ago      99.5 MB
myimage             latest              f13f0e49870b        16 minutes ago      99.5 MB
myimage3            latest              f13f0e49870b        16 minutes ago      99.5 MB
python              3.5-alpine          9691bd606b6d        7 days ago          89.3 MB

**Repository + Tag(Version)**

HQSML-151665:Step1a pkrish00c$ docker build -t helloworld:2 .
Sending build context to Docker daemon 33.48 MB
.
.
.
Successfully built 8a5b837c6ac4
HQSML-151665:Step1a pkrish00c$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
myimage2            latest              678b27035723        55 minutes ago      99.5 MB
myimage3            latest              f13f0e49870b        About an hour ago   99.5 MB
myimage             latest              f13f0e49870b        About an hour ago   99.5 MB
**helloworld          1                   8a5b837c6ac4        About an hour ago   99.5 MB**
**helloworld          2                   8a5b837c6ac4        About an hour ago   99.5 MB**
helloworld          latest              8a5b837c6ac4        About an hour ago   99.5 MB
python              3.5-alpine          9691bd606b6d        7 days ago          89.3 MB