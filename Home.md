Welcome to the deep-learning-sphinx wiki!

$ virtualenv --system-site-packages ~/sphinx
intel@intel:~$ source ~/sphinx/bin/activate
(sphinx) intel@intel:~$ pip install sphinx

1 mkdir sphinix-pages-test (local)
/home/intel/html_doc/sphinx-pages-test
(sphinx) intel@intel:~/html_doc/sphinx-pages-test/sphinx-pages-1$ 

2: visit to  https://github.com/livingThingsNow/sphinx-pages-1

(sphinx) intel@intel:~/html_doc/sphinx-pages-test$ git clone https://github.com/livingThingsNow/sphinx-pages-1.git
Cloning into 'sphinx-pages-1'...
remote: Enumerating objects: 190, done.
remote: Total 190 (delta 0), reused 0 (delta 0), pack-reused 190
Receiving objects: 100% (190/190), 1.45 MiB | 1.63 MiB/s, done.
Resolving deltas: 100% (85/85), done.
3:
(sphinx) intel@intel:~/html_doc/sphinx-pages-test/sphinx-pages-1$ sphinx-build -b html . _build
----------------------------------------------------------------
The HTML pages are in _build.
file:///home/intel/html_doc/sphinx-pages-test/sphinx-pages-1/_build/index.html

file:///home/intel/html_doc/sphinx-pages-test/sphinx-pages-1/_build/_sources/index.rst.txt

html_doc → sphinx-pages-test→ sphinx-pages-1 → 
sphnix-pages.rts
index.rts

(sphinx) intel@intel:~/html_doc/sphinx-pages-test/sphinx-pages-1$ 
(sphinx) intel@intel:~/html_doc/sphinx-pages-test/sphinx-pages-1$ sphinx-build -b html . _build

4: sudo su
rm -r  .git 
exit 

5: 
git init
git add -A
git commit -m "init"

create sphinx-sample file on github.com 
go to git hub → New Repository → Repository Name*  deep-learning-sphinx  → Create repository

5: 
echo "# -deep-learning-sphinx" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/livingThingsNow/-deep-learning-sphinx.git
git push -u origin master

push an existing repository from the command line
git remote add origin https://github.com/livingThingsNow/-deep-learning-sphinx.git
git push -u origin master


(sphinx) intel@intel:~/html_doc/sphinx-pages-test/sphinx-pages-1$ git remote add origin https://github.com/livingThingsNow/-deep-learning-sphinx.git
(sphinx) intel@intel:~/html_doc/sphinx-pages-test/sphinx-pages-1$ git push -u origin master
Username for 'https://github.com': livingThingsNow
Password for 'https://livingThingsNow@github.com'

(sphinx) intel@intel:~/html_doc/sphinx-pages-test/sphinx-pages-1$ ./sphinx-2-gh-pages-converter.sh
