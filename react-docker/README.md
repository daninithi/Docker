packge.json
"scripts": {
    "dev": "vite --host",
}

docker build -t react-docker .
docker run -p 5173:5173 react-docker

 <!--auto update -->
 docker run -p 5173:5173 -v "$(pwd):/app" -v /app/node_modules react-docker 
