## Using Vagrant
This is a guide to setup a local instance of Parse Server using the Vagrantfile in this repo.  

To follow this guide you need to have vagrant installed. [Vagrantup.com](https://www.vagrantup.com/)

1. Clone this repo.
2. Open Vagrant/Vagrantfile in a text editor.
3. Set the $path_to_project_localy $path_to_project_on_server variables at the top of the file.   
For example, if you choose to use the included example app, you could write:
```ruby
$path_to_project_localy = '/path/to/ExampleApp'
$path_to_project_on_server = '/App'
```
4. In the Vagrant folder run ```vagrant up```.
5. Once the VM is set up, run ```vagrant ssh``` to enter the VM.
6. Now that you're inside the VM run mongodb-runner start to start a local instance of mongodb.
7. Navigate to your project directory and run ```npm start```.  
Your Parse Server app should now be running at http://localhost:1337/parse.  
If you're using the ExampleApp, go to http://localhost:1337/test to make sure everything is setup correctly.
