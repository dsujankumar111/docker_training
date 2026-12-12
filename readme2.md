
2. Common Docker Errors, Root Causes & Fixes


Error Message / Symptom	Common Root Cause	Fix & Diagnostic Command
Exited (1) immediately on docker run	Missing required environment variable (e.g., POSTGRES_PASSWORD), syntax error in app code, or wrong CMD/ENTRYPOINT.	Run docker logs <name> to read the exact startup error, delete the container (docker rm <name>), and recreate it with the fix.
Exited (137) (Killed)	Out of Memory (OOMKilled)—the Linux kernel killed the container because it exceeded its memory limit, or someone ran docker kill.	Check docker inspect -f '{{.State.OOMKilled}}' <name>. Increase container --memory limit or fix memory leaks.
Exited (126) / Exited (127)	126: Entrypoint script lacks execute permission (chmod +x).
127: Command or binary not found inside the image.	Run chmod +x entrypoint.sh before COPY in your Dockerfile, or verify the binary path inside the base image.
Bind for 0.0.0.0:8080 failed: port is already allocated	Another container or local host process is already listening on port 8080.	Find what holds the port (docker ps or ss -tulpn | grep 8080 on Linux) and map a free host port (e.g., -p 8081:80).
Cannot connect to the Docker daemon	Docker Desktop isn't started (Windows/macOS), the docker service is stopped (Linux), or your user lacks permissions.	Start Docker Desktop, or on Linux run sudo systemctl start docker and add your user to the docker group (sudo usermod -aG docker $USER).
COPY failed: file not found in build context	Typo in Dockerfile, file is outside the folder where docker build was run, or it is listed in .dockerignore.	Verify paths relative to the build context directory (.) and inspect .dockerignore.
App is Up, but localhost:5000 refuses connection	The app inside the container is listening on 127.0.0.1 (loopback) instead of 0.0.0.0, or the wrong container port was mapped in -p.	Bind your server to 0.0.0.0 (e.g., app.run(host="0.0.0.0", port=5000)) and verify PORTS in docker ps.
Container cannot reach another container by name	Both containers are on the default bridge network, which does not support automatic DNS resolution.	Create a custom bridge network (docker network create app-net) and attach both containers with --network app-net.
no space left on device	Accumulated old images, stopped containers, build cache, or massive container JSON logs filling disk space.	Check usage with docker system df and clean up with docker system prune -a (add --volumes only if safe).
