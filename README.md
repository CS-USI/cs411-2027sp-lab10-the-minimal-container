# CS411 Spring 2027 · Lab 10: The Minimal Container

Read the included handout. The Go service is complete; your task is to replace the deliberately single-stage, root-running `Dockerfile` and incomplete `.dockerignore` with a minimal multi-stage image.

```sh
go test ./...
python verify_image.py
docker build -t cs411-lab10 .
docker run --rm -d --name cs411-lab10-check -p 18080:8080 cs411-lab10
```

Then request `http://localhost:18080/health`, inspect `docker image history cs411-lab10`, `docker image inspect cs411-lab10`, and `docker top cs411-lab10`. Stop the container with `docker stop cs411-lab10-check`. The unchanged starter passes Go tests but fails the public static image checks. Docker engine access is needed for build/runtime evidence.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-lab10-the-minimal-container.git
cd cs411-2027sp-lab10-the-minimal-container
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

