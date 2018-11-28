
## Performance Tuning

## [Asynchronous Actions and Polling](https://docs.ansible.com/ansible/2.5/user_guide/playbooks_async.html)


time ansible-playbook playbook/restart_stack.yml

--#  packages

vagrant@Control:~/ansible$ ansible-playbook sites.yml --list-tags     
 [WARNING]: Found both group and host with same name: control         
                                                                      
                                                                      
playbook: sites.yml                                                   
                                                                      
  play #1 (all): all    TAGS: []                                      
      TASK TAGS: []                                                   
                                                                      
  play #2 (control): control    TAGS: []                              
      TASK TAGS: [packages]                                           
                                                                      
  play #3 (loadbalancer): loadbalancer  TAGS: []                      
      TASK TAGS: []                                                   
                                                                      
  play #4 (database): database  TAGS: []                              
      TASK TAGS: []                                                   
                                                                      
  play #5 (webserver): webserver        TAGS: []                      
      TASK TAGS: []                                                   



--------------------------------------------
https://github.com/lakshmiprasannagit/Ansible


