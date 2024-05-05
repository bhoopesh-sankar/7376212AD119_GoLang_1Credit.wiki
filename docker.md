# creating docker image

### -- To ckeck whether the docker is installed or not use the command
```
docker --version
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/337f45c5-8684-4df6-ac1f-963210fa7b81)

### -- then get the docker images using the command
```
docker images
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/4a254ff5-2df3-47ab-b310-3232ca0008f4)

### -- to get the docker container using the command 
```
docker ps
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/7cb9d028-0e52-4086-ae1b-ddf6f4c692e8)

### --Then create the Dockerfile and add the following code 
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

### --Then build the docker file using the command
```
docker build . -t username/imagename
```
### --Then the image is added , to verify that use the command 
```
docker images
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/aaf81b48-9ff7-483b-a9aa-8ffe554573ef)

### --Then do multistage build in new docker file using the following codes
```
FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

COPY *.go ./

RUN go build -o /hello_go_http
# Create a new release build stage
FROM gcr.io/distroless/base-debian10

# Set the working directory to the root directory path
WORKDIR /

# Copy over the binary built from the previous stage
COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]
```
![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/7c200f5f-b6bb-422f-b54c-0945e3b4ee87)

### --The added image

![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/1108f1c9-25b3-4cac-9daf-3774f7c3ce1f)

### --Then push the multistage image in the docker hub using the command
```
docker push bhoopeshsankar/7376212ad119_multistage
```

![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/b1e656db-79c7-4d44-a607-181a6b2ea717)

### --The image in the docker hub

![image](https://github.com/bhoopesh-sankar/7376212AD119_GoLang_1Credit/assets/105773196/729159af-6c12-45c9-a887-7cbe4ab13659)

