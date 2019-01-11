# Images

## Hub Image
The image we use for JupyterHub is the default image which is used in the [Zero-To-JupyterHub Guide](https://zero-to-jupyterhub.readthedocs.io/en/latest/). However, due to the need of a modified LDAPAuthenticator, we were forced to build our own hub image based on the one from the guide.

This custom hub image simply copies our modified [ldapauthenticator.py](https://github.com/AnotherCodeArtist/KuberHub/blob/master/ldapauthenticator.py) into the installation directory of the authenticator and replaces the original file.

```Dockerfile
FROM jupyterhub/k8s-hub:0.7.0

USER root
COPY ldapauthenticator.py /usr/local/lib/python3.6/dist-packages/ldapauthenticator
```

## Teacher Notebook
The following image is used for the teacher notebook: [Teacher Notebook with Nbgrader](https://hub.docker.com/r/fhjima/teachernotebook).

This image executes a bash script at the end called `start.sh` which performs some important tasks.
```Dockerfile
RUN chmod ugo+x /usr/local/bin/start.sh
```
The script includes the creation of users and groups for both teachers and students.
```bash
if [[ ! -z "$TEACHER_GID" ]] ; then # if the environment variable 'TEACHER_GID' exists, the user and group for the teacher are created
    echo "Creating group teachers with ID $TEACHER_GID"
    groupadd -g $TEACHER_GID teachers
    echo "Creating user $JUPYTERHUB_USER"
    adduser --uid $NB_UID --no-create-home --disabled-password --gecos "" --gid $TEACHER_GID $JUPYTERHUB_USER
adduser --uid $NB_UID --no-create-home --disabled-password --gecos "" --gid $TEACHER_GID $JUPYTERHUB_USER
else  # otherwise the user and group for the student are created
    echo "Creating group students with ID $NB_GID"
	groupadd -g $NB_GID students
	echo "Creating user $JUPYTERHUB_USER"
	adduser --uid $NB_UID --no-create-home --disabled-password --gecos "" --gid $NB_GID $JUPYTERHUB_USER
fi
```
The `NB_UID`, `TEACHER_GID` and `NB_GID` are passed in the [config.yml](https://github.com/AnotherCodeArtist/KuberHub/blob/master/config.yml#L42-L54) when a notebook is started. Depending on whether it's a teacher or student notebook, the corresponding environment variable is set.

For our purposes we use __200:2000__ (userID:groupID) for the teacher and __201_2001__ for the students.

## Student Notebook
The following image is used for the student notebook: [Student Notebook without Nbgrader](https://hub.docker.com/r/fhjima/studentnotebook).

The student image is based on the teacher notebook and disables the Formgrader in order that only the teacher can created and release assignments.