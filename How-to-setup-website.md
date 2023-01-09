  1. add system user 'website' (if domain is 'website.com')
  2. create dir /home/website/spot
  3. git clone repo to this dir
  4. 'cd spot' and 'prove -l' to check dependencies
  5. mkdir /var/www/website.com
  6. chown -R website:website /var/www/website.com/
  7. chmod -R 755 /var/www/website.com
  8. setup /etc/nginx/conf.d/website.com.conf (example in repo)
  9. restart nginx
  10. now go to dir /var/www/website.com
  11. setup /var/www/website.com/launcher.conf
  12. setup /var/www/website.com/main.conf
  13. run './bin/launcher.pl --command=rsync'
  14. manually copy templates from /home/website/spot/tpl to /var/www/website.com/tpl
  15. run './bin/launcher.pl --command=init'
  16. create dirs 'log', 'tmp', 'html'
  17. run './bin/launcher.pl --command=start'
  18. update domain A-records to server IP (and wait until its in effect)
  19. certbot --nginx (read https://www.itzgeek.com/how-tos/linux/debian/how-to-install-lets-encrypt-ssl-certificate-for-nginx-on-debian-11.html )
  20. update /var/www/website.com/main.conf (https in site host)
  21. in browser open website.com/admin/ and enter your login and password
