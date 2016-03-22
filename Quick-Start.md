**mosquito** is simple and easy, you only need a couple of minutes to have a fully operational website running on your computer. Just follow these steps :

- Download the latest mosquito release from the project repository : https://github.com/alterebro/mosquito/releases/latest and unzip the package or clone it : 
`git clone --depth=1 git://github.com/alterebro/mosquito.git`

- Open a terminal and go wherever you have put the unpacked mosquito files 
`cd /my/folder/mosquito/`

- Run the build script 
`$ php -f index.php build`
This command will generate the static site on the folder /dist

- Preview your generated site, with the following command 
`$ php -S localhost:8000 -t dist `
a local web server will start on the URL http://localhost:8000

- That's all, now you can modify the contents of the site by creating/editing markdown files on the /content folder.

## Ultra Fast Start

Using this other option is even faster, open a terminal, run the following one-liner command and you'll have a mosquito site running on the URL http://localhost:8000 in a matter of seconds.

    mkdir mosquito && curl -L https://github.com/alterebro/mosquito/tarball/master | tar zx -C mosquito --strip-components=1 && cd mosquito && php -f index.php build && php -S localhost:8000 -t dist


