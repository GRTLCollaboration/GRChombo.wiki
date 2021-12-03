A short guide on how to set up a black hole binary simulation on your computer. Should take around 15 min to set it up on any system.  

Video with description: https://www.youtube.com/watch?v=6xOZxA_Oz-I&t=265s&ab_channel=GRChombo 

Webpage: 
https://www.grchombo.org/

Github link: 
https://github.com/GRChombo

Docker-hub link:
https://hub.docker.com/r/grchombo/grchombo

Docker commands: 
docker pull grchombo/grchombo 
docker run -v $(pwd):/settings -it grchombo/grchombo 

For Windows command prompt 
docker run -v /d/path/to/my/folder:/GRChombo/Examples/BinaryBH/hdf5 -it grchombo/grchombo
