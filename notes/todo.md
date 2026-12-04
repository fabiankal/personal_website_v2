Going forward
Whenever you want to update the live site:

1) Edit source in personal_website_v2
2) quarto render
3) cp -r docs/* fabiankal.github.io/
4) cd fabiankal.github.io
5) git add .
6) git commit -m ""
7) git push


Whenever you want to save the status of the whole website:

Normal github workflow in the main folder