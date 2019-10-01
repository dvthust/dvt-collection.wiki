### Article
* [Docker for Beginners](https://dzone.com/articles/part-4-docker-images-in-more-details)
* [How To Setup Laravel In Docker Container](https://appdividend.com/2018/04/12/how-to-setup-laravel-in-docker-container/) - [Laradock ](http://laradock.io/)
* [Find the dependent child images on Docker](https://gist.github.com/Siva-Charan/db7bd84ad2ca2b0779d87a75e6bb4176)
* [Cài đặt dự án Laravel với laradock](https://viblo.asia/p/docker-cai-dat-du-an-laravel-voi-laradock-gDVK293e5Lj)
* [Xây dựng môi trường Production với Laradock](https://viblo.asia/p/docker-xay-dung-moi-truong-production-voi-laradock-L4x5xE8gKBM)
* [How to Enable SSH as root on AWS Ubuntu Instance](https://tecadmin.net/how-to-enable-ssh-as-root-on-aws-ubuntu-instance/)
* [Triển khai dự án laravel với laradock](https://techblog.vn/trien-khai-du-an-laravel-voi-laradock-p3)

### Tips & Tricks
* Setup Laradock for multi project : Đổi các file conf trong nginx/sites, mặc định thư mục /var/www của các file conf trong nginx/sites sẽ trỏ tới thư mục chứa laradock repository, chú ý đổi đoạn root cho phù hợp.
* [OS X: How to Convert a Terminal Command Into a Double-Clickable Desktop File](https://www.macobserver.com/tmo/article/os-x-how-to-convert-a-terminal-command-into-a-double-clickable-desktop-file)

### Docker command
* docker restart $(docker ps -a -q) : Restart all current running containers.
* docker ps : shows only currently running containers.
* docker ps -a : list all docker containers.
* docker images : lists all the images on your local system
* docker build -t docker-whale : command reads the Dockerfile in the current directory and processes its instructions one by one to build an image called docker-whale on your local machine.
* docker tag 7d9495d03763 maryatdocker/docker-whale:latest : 
* docker login : Before you can push the image to Docker Hub, you need to log in
* docker push : Push your tagged image to Docker Hub
* docker rmi -f 7d9495d03763 : Remove image. You can refer to an image by its ID or its name. 
* docker run yourusername/docker-whale :  pull and run the docker-whale image, substituting your Docker Hub username.
* docker run -v <local dir>:<container dir> : Ví dụ mình muốn mount /var/www/html trong container tới đường dẫn local trên máy chủ của mình ~/docker-project/lara-new
* docker run --port 3307:3306 image : Mình muốn export cổng 3306 trong container ra máy local là 3307
* docker run --name containerName image : Mình muốn đặt tên cho container của mình khi nó đượct tạo ra
* docker run --volume pathOnMyComputer:intheContainer image : Mình muốn mount giữa folder làm việc bên ngoài với thằng trong container tương ứng
* docker run --port 3307:3306 --name MySql .... mysql : Đó bây giờ mình muốn nhiều tùy chọn vừa đặt tên, export cổng, vừa mount thư mục thì gộp các lênh bên trên lại.
* docker start/stop containerId : Start/Stop specific Container by Id.



### Theory
* Volume là cách dễ dàng để chia sẻ vùng nhớ giữa máy chủ của mình và container. Nó được tạo ra trong suốt quá trình container được chạy và luôn được đồng bộ
* Expose port : Ví dụng mình dùng mysql container, bên ngoài mình cài mysql-workbench để làm việc. Mặc định bên trong container sẽ setup cổng đối với mysql là 3306 đúng không, nhưng nếu mà bên ngoài máy local của mình đã sử dụng port 3306 cho mục đích nào đó => Conflict. Và mình sẽ không thể dùng workbench tạo connection tới port 3306 được. Làm việc với docker mình có thể export cổng bên trong container ra cổng bên ngoài tương ứng. Ví dụ trong conatainer port 3306 của mysql thì mình sẽ export nó ra bên ngoài là 3307 chẳng hạn => Vấn đề được giải quyết
* 