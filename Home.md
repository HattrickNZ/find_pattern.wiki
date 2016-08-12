
Example of the .py script working 

> root@4461f768e343:/github/find_pattern/html_files_option2_php# python
> Python 2.7.9 (default, Mar  1 2015, 12:57:24)
> [GCC 4.9.2] on linux2
> Type "help", "copyright", "credits" or "license" for more information.
> >>>
> root@4461f768e343:/github/find_pattern/html_files_option2_php#
> root@4461f768e343:/github/find_pattern/html_files_option2_php# ls -alth
> total 71K
> drwxrwxrwx 1 1000 staff 4.0K Aug 12  2016 .
> -rwxrwxrwx 1 1000 staff  289 Aug 12 02:45 file.html
> -rwxrwxrwx 1 1000 staff  519 Aug 12 02:43 find_pattern.py
> -rwxrwxrwx 1 1000 staff   34 Aug 12 00:02 helloworld.py
> -rwxrwxrwx 1 1000 staff  14K Aug 11 23:47 2G_3G_vlr_attached_day.html
> -rwxrwxrwx 1 1000 staff  11K Aug 11 23:47 2G_3G_Throughput_Volume_hour.html
> -rwxrwxrwx 1 1000 staff  11K Aug 11 23:47 2G_3G_Throughput_Volume_day.html
> -rwxrwxrwx 1 1000 staff  14K Aug 11 23:47 2G_3G_sgsn_attach_pdp_day.html
> -rwxrwxrwx 1 1000 staff  13K Aug 11 23:47 2G_3G_Overview_Dashboard_week.html
> drwxrwxrwx 1 1000 staff 4.0K Aug 11 23:47 ..
> root@4461f768e343:/github/find_pattern/html_files_option2_php# cat file.html
> some pile of text
> or other
> <!-- Footer part at bottom of page-->
> <div id="footer">
>    <div class="row col-md-2 col-md-offset-5">

>     <p class="text-muted">&copy; 2014. Core Team</p>
>   </div>

>     <div id="downloadlinks">
>     <!-- downloadlinks go here-->
>     </div>
> </div>
> and more maybe.root@4461f768e343:/github/find_pattern/html_files_option2_php# cat find_pattern.py
> # -*- coding: utf-8 -*-
> html_files = ['file.html']
> copyright = '<p class="text-muted">&copy; 2014. Core Team</p>'
> new_copyright = """<?php
>         $year = date("Y");
>         echo "<p class='text-muted'>© $year. Core Team</p>";
>         ?>"""
> for html_file_path in html_files:
>         with open(html_file_path) as html_file:
>                 html = html_file.read()

>         if copyright in html:
>                 php_file_path = html_file_path.replace('.html', '.php')
>                 with open(php_file_path, "w") as php_file:
>                         php = html.replace(copyright, new_copyright)
>                         php_file.write(php)root@4461f768e343:/github/find_pattern/html_files_option2_php#
> root@4461f768e343:/github/find_pattern/html_files_option2_php#
> root@4461f768e343:/github/find_pattern/html_files_option2_php# python find_pattern.py
> root@4461f768e343:/github/find_pattern/html_files_option2_php# ls -alth
> total 72K
> -rwxrwxrwx 1 1000 staff  325 Aug 12  2016 file.php
> drwxrwxrwx 1 1000 staff 4.0K Aug 12  2016 .
> -rwxrwxrwx 1 1000 staff  289 Aug 12 02:45 file.html
> -rwxrwxrwx 1 1000 staff  519 Aug 12 02:43 find_pattern.py
> -rwxrwxrwx 1 1000 staff   34 Aug 12 00:02 helloworld.py
> -rwxrwxrwx 1 1000 staff  14K Aug 11 23:47 2G_3G_vlr_attached_day.html
> -rwxrwxrwx 1 1000 staff  11K Aug 11 23:47 2G_3G_Throughput_Volume_hour.html
> -rwxrwxrwx 1 1000 staff  11K Aug 11 23:47 2G_3G_Throughput_Volume_day.html
> -rwxrwxrwx 1 1000 staff  14K Aug 11 23:47 2G_3G_sgsn_attach_pdp_day.html
> -rwxrwxrwx 1 1000 staff  13K Aug 11 23:47 2G_3G_Overview_Dashboard_week.html
> drwxrwxrwx 1 1000 staff 4.0K Aug 11 23:47 ..
> root@4461f768e343:/github/find_pattern/html_files_option2_php# cat file.php
> some pile of text
> or other
> <!-- Footer part at bottom of page-->
> <div id="footer">
>    <div class="row col-md-2 col-md-offset-5">

>     <?php
>         $year = date("Y");
>         echo "<p class='text-muted'>© $year. Core Team</p>";
>         ?>
>   </div>

>     <div id="downloadlinks">
>     <!-- downloadlinks go here-->
>     </div>
> </div>
> and more maybe.root@4461f768e343:/github/find_pattern/html_files_option2_php# git status
> On branch master
> Your branch is up-to-date with 'origin/master'.
> Untracked files:
>   (use "git add <file>..." to include in what will be committed)

>         ./

> nothing added to commit but untracked files present (use "git add" to track)
> root@4461f768e343:/github/find_pattern/html_files_option2_php# cd ..
> root@4461f768e343:/github/find_pattern# git status
> On branch master
> Your branch is up-to-date with 'origin/master'.
> Untracked files:
>   (use "git add <file>..." to include in what will be committed)

>         html_files_option2_php/

> nothing added to commit but untracked files present (use "git add" to track)
> root@4461f768e343:/github/find_pattern# git add .
> root@4461f768e343:/github/find_pattern# git commit -m ""
> Aborting commit due to empty commit message.
> root@4461f768e343:/github/find_pattern# git commit -m "see the  html_files_option2_php folder for the working python script - command log in wiki page"
> [master 772dc2c] see the  html_files_option2_php folder for the working python script - command log in wiki page
>  9 files changed, 1998 insertions(+)
>  create mode 100644 html_files_option2_php/2G_3G_Overview_Dashboard_week.html
>  create mode 100644 html_files_option2_php/2G_3G_Throughput_Volume_day.html
>  create mode 100644 html_files_option2_php/2G_3G_Throughput_Volume_hour.html
>  create mode 100644 html_files_option2_php/2G_3G_sgsn_attach_pdp_day.html
>  create mode 100644 html_files_option2_php/2G_3G_vlr_attached_day.html
>  create mode 100644 html_files_option2_php/file.html
>  create mode 100644 html_files_option2_php/file.php
>  create mode 100644 html_files_option2_php/find_pattern.py
>  create mode 100644 html_files_option2_php/helloworld.py
> root@4461f768e343:/github/find_pattern#
> root@4461f768e343:/github/find_pattern#
> root@4461f768e343:/github/find_pattern#
> root@4461f768e343:/github/find_pattern# git push -u origin master
> Username for 'https://github.com': hattricknz
> Password for 'https://hattricknz@github.com':
> Counting objects: 6, done.
> Compressing objects: 100% (5/5), done.
> Writing objects: 100% (6/6), 1.20 KiB | 0 bytes/s, done.
> Total 6 (delta 1), reused 0 (delta 0)
> To https://github.com/HattrickNZ/find_pattern.git
>    1450e87..772dc2c  master -> master
> Branch master set up to track remote branch master from origin.
> root@4461f768e343:/github/find_pattern#
> root@4461f768e343:/github/find_pattern#
> root@4461f768e343:/github/find_pattern#
