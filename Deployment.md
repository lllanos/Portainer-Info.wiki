
## # Deployment

Portainer is built to run on Docker and is really simple to deploy.

Portainer deployment scenarios can be executed on any platform unless specified.
Quick start

Deploying Portainer is as simple as:

**_$ docker run -d -p 9000:9000 --restart always -v /var/run/docker.sock:/var/run/docker.sock -v /opt/portainer:/data portainer/portainer_**

Voilà, you can now access Portainer by pointing your web browser at http://DOCKER_HOST:9000

Ensure you replace DOCKER_HOST with the address of the Docker host where Portainer is running.

Note 1: The _**-v /var/run/docker.sock:/var/run/docker.sock**_ option is available on Linux environments only.

Note 2: The **_-v /opt/portainer:/data_** option will persist Portainer data in /opt/portainer on the host where Portainer is running. You can specify another location on your filesystem.

Note 3: If your host is using SELinux, you’ll need to pass the --privileged flag to the Docker run command:

_**$ docker run -d --privileged -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v /opt/portainer:/data portainer/portainer**_

You’ll then be prompted to specify a new password for the admin account. After specifying your password, you’ll be able to connect to the Portainer UI.
Manage a new Docker environment

After your first authentication, Portainer will ask you information about the Docker environment you want to manage.

You’ll have the following choices:

    Not available for Windows native Containers (Windows Server 2016) - Manage the local engine where Portainer is running (you’ll need to bind mount the Docker socket via -v /var/run/docker.sock:/var/run/docker.sock on the Docker CLI when running Portainer)
    Manage a remote Docker engine, you’ll just have to specify the url to your Docker endpoint, give it a name and TLS info if needed

Declare initial endpoint via CLI

You can specify the initial endpoint you want Portainer to manage via the CLI, use the -H flag and the tcp:// protocol to connect to a remote Docker endpoint:

_``**$ docker run -d -p 9000:9000 portainer/portainer -H tcp://<REMOTE_HOST>:<REMOTE_PORT>**``_

Ensure you replace REMOTE_HOST and REMOTE_PORT with the address/port of the Docker engine you want to manage.

You can also bind mount the Docker socket to manage a local Docker engine (not available for Windows Containers (Windows Server 2016)):

_**$ docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer -H unix:///var/run/docker.sock**_

Connect to a Swarm cluster

Portainer will automatically detect if your endpoint is part of a Swarm cluster (either Docker Swarm or Swarm mode).

Note: Ensure you connect to either a primary node when connecting to a Docker Swarm cluster or a manager node when connecting to a cluster created with Docker swarm mode.

As simple as:

_**$ docker run -d -p 9000:9000 portainer/portainer -H tcp://<SWARM_MANAGER_IP>:2375**_

Alternatively, if you’re using swarm mode, you can also deploy it as a service in your cluster:

_**$ docker service create \**_
    _**--name portainer \**_
    _**--publish 9000:9000 \**_
    _**--constraint 'node.role == manager' \**_
    _**--mount type=bind,src=//var/run/docker.sock,dst=/var/run/docker.sock \**_
    _**portainer/portainer \**_
    _**-H unix:///var/run/docker.sock**_

Connect to a Docker engine with TLS enabled

If your Docker engine is protected using TLS, you’ll need to ensure that you have access to CA, the certificate and the public key used to access your Docker engine.

You can upload the required files via the Portainer UI or use the --tlsverify flag on the CLI.

Portainer will try to use the following paths to the files specified previously (on Linux, see the configuration section for details about Windows):

    CA: /certs/ca.pem
    certificate: /certs/cert.pem
    public key: /certs/key.pem

You must ensure these files are present in the container using a bind mount:

_**$ docker run -d -p 9000:9000 -v /path/to/certs:/certs portainer/portainer -H tcp://<DOCKER_HOST>:<DOCKER_PORT> --tlsverify**_

You can also use the --tlscacert, --tlscert and --tlskey flags if you want to change the default path to the CA, certificate and key file respectively:

_**$ docker run -d -p 9000:9000 -v /path/to/certs:/certs portainer/portainer -H tcp://<DOCKER_HOST>:<DOCKER_PORT> --tlsverify --tlscacert /certs/myCa.pem --tlscert /certs/myCert.pem --tlskey /certs/myKey.pem**_

Persist Portainer data

By default, Portainer will store its data inside the container in the /data folder on Linux (C:\data on Windows, this can be changed via CLI, see configuration).

You’ll need to persist Portainer data to keep your changes after restart/upgrade of the Portainer container. You can use a bind mount to persist the data on the Docker host folder:

_**$ docker run -d -p 9000:9000 -v /path/on/host/data:/data portainer/portainer**_

On Windows:

_**$ docker run -d -p 9000:9000 -v C:\ProgramData\Portainer:C:\data portainer/portainer**_

If you deployed Portainer as a Docker Swarm service:

_**$ docker service create \**_
    _**--name portainer \**_
    _**--publish 9000:9000 \**_
    _**--constraint 'node.role == manager' \**_
    _**--mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \**_
    _**--mount type=bind,src=/path/on/host/data,dst=/data \**_
    _**portainer/portainer \**_
    _**-H unix:///var/run/docker.sock**_

Secure Portainer using SSL

By default, Portainer’s web interface and API is exposed over HTTP. This is not secured, it’s recommended to enable SSL in a production environment.

To do so, you can use the following flags _**--ssl, --sslcert and --sslkey:**_

**_$ docker run -p 443:9000 -v ~/local-certs:/certs portainer/portainer --ssl --sslcert /certs/portainer.crt --sslkey /certs/portainer.key_**

You can use the following commands to generate the required files:

_**$ openssl genrsa -out portainer.key 2048**_
_**$ openssl ecparam -genkey -name secp384r1 -out portainer.key**_
_**$ openssl req -new -x509 -sha256 -key portainer.key -out portainer.crt -days 3650**_

Note that Certbot could be used as well to generate a certificate and a key.
Without Docker

Portainer binaries are available on each release page: Portainer releases

Download and extract the binary to a location on disk:

_**$ cd /opt**_
_**$ wget https://github.com/portainer/portainer/releases/download/1.16.4/portainer-1.16.4-linux-amd64.tar.gz**_
_**$ tar xvpfz portainer-1.16.4-linux-amd64.tar.gz**_

Then just use the portainer binary as you would use CLI flags with Docker.

Note: Portainer will try to write its data into the /data folder by default. You must ensure this folder exists first.

_**$ mkdir /data**_
_**$ cd /opt/portainer**_
_**$ ./portainer**_

You can use the -p flag to serve Portainer on another port:

_**$ ./portainer -p :8080**_

You can change the folder used by Portainer to store its data with the -d flag:

_**$ ./portainer -d /opt/portainer-data**_


