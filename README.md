Lighthouse-role
=========

Role installs nginx, configs it and runs lighthouse

Role Variables
--------------

| var | description |
| --- | --- |
| web_root | folder where to put lighthouse files |
| nginx_listen_port | port to listen to |
| nginx_server_name | dimain_name |


Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: lighthouse }

License
-------

BSD

Author Information
------------------

Aynur Shauerman
