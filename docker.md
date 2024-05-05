##creating docker image

-- To ckeck whether the docker is installed or not use the command
```
docker --version
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/337f45c5-8684-4df6-ac1f-963210fa7b81)

-- then get the docker images using the command
```
docker images
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/4a254ff5-2df3-47ab-b310-3232ca0008f4)

-- to get the docker container using the command 
```
docker ps
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/7cb9d028-0e52-4086-ae1b-ddf6f4c692e8)

--Then create the Dockerfile and add the following code 
```
# Create build stage based on buster image
FROM golang:1.16-buster AS builder

# Create working directory under /app
WORKDIR /app

# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./

# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./

# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http

# Make sure to expose the port the HTTP server is using
EXPOSE 8080

# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]
```

--Then build the docker file using the command
```
docker build . -t username/imagename
```
--Then the image is added , to verify that use the command 
```
docker images
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/aaf81b48-9ff7-483b-a9aa-8ffe554573ef)


##open the docker desktop
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/280e8f7c-e5ce-4ad9-a35b-bfc4057c2bbf)
