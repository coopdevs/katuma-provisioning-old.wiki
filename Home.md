## Install dependencies 

1. Before diving into your first project, please [install the latest version of Vagrant](https://www.vagrantup.com/docs/installation/).
2. And because we will be using [VirtualBox](https://www.virtualbox.org/) as our provider for the getting started guide, please install that as well.
3. Install [Ansible](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-on-mac-osx) >= 2.1. We recommend running version 2.1.2.0 as it's the one we run.
 
## Setup 

1. [Git](https://www.atlassian.com/git/tutorials/install-git) clone repo Katuma Provisioning in your development directory:

        > git clone https://github.com/coopdevs/katuma-provisioning.git
        > cd katuma-provisioning
        > git submodule update --init --recursive

2. Start vagrant. The command below will first download the vagrant box, this might take some time.
        
        > vagrant up 

NOTE: You will be prompted twice. First for sudo password: **`ubuntu`** and after for vault password: **`kakaka22`**

### Backend application setup (Ruby on Rails)
1. Enter through SSH:

        > vagrant ssh
        > git clone https://github.com/coopdevs/katuma.git
        > cd katuma

2. Install the application dependencies:

        > bundle install

3. Setup database
      
        > bundle exec rake db:setup

3. Run the application:

        > bundle exec rails s

### Frontend application setup (Node.js)
1. Enter through SSH:

        > vagrant ssh
        > git clone https://github.com/coopdevs/katuma-web.git
        > cd katuma-web

2. Install the application dependencies:

        > yarn install

3. Run the application:

        > NODE_HOST='0.0.0.0' yarn run dev