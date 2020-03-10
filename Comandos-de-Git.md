**# Crea un nuevo repositorio en la línea de comando**
git init README.md
git commit -m "first commit"
git remote add origin https://github.com/Floricela/venta.git
git push -u origin master
Empujar un repositorio existente desde la línea de comando
git remote add origin https://github.com/Floricela/venta.git
git push -u origin master
Se usa para establecer un email:
git config --global user.email sam@google.com
El siguiente comando agrega un nombre de archivo temp.txt en el directorio local del index:
git add temp.txt
Muestra la lista de los archivos que se han cambiado junto con los archivos que están por ser añadidos o comprometidos. 
git status
Envía los cambios que se han hecho en la rama principal de los repertorios remotos que están asociados con el directorio que está trabajando. 

git push origin master

Para resetear el index y el directorio que está trabajando al último estado comprometido se usa este comando:
git reset - -hard HEAD

b