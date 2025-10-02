Lighthouse
=========

An Ansible role that installs and configures Lighthouse, a load testing tool developed by VK.



Role Variables
--------------

lighthouse_vcs: The Git repository URL for Lighthouse (default: "https://github.com/VKCOM/Lighthouse.git")
lighthouse_local_dir: The local directory where Lighthouse will be cloned (default: "/usr/share/nginx/html/lighthouse")


Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: lighthouse }

License
-------

MIT

Author Information
------------------

Gor Hovhannisyan
