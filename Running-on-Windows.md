1. Download and Install Docker for Windows from <https://hub.docker.com/editions/community/docker-ce-desktop-windows>. Click the "Get Docker" button on the page.
2. Click Start, type PowerShell, and then click Windows PowerShell.
3. In the black terminal window that opens up, type the following command exactly:

`docker run --rm --volume /c:/output captn3m0/cosmere-books:latest`

After the complete script runs (this might take a while), you should find all the books in the `C:\`.