Program 2 - Multi-Stage Docker Build (Node.js Express)

1. Clone and open folder
   git clone https://github.com/haricharanv/p2.git
   cd p2

2. Build Docker image
   docker build -t p2 .

3. Run container
   docker run -d -p 3000:3000 --name p2 p2

4. Check image and container
   docker images
   docker ps

5. Test output
   curl http://localhost:3000
   or open http://localhost:3000 in browser

6. View logs (optional)
   docker logs p2

7. Cleanup
   docker rm -f p2
   docker rmi p2
