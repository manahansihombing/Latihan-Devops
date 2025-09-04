# masuk ke folder repo kamu
cd <nama-folder-repo>

# buat branch baru
git checkout -b shadow-pull

# bikin file isi bebas
echo "Pull Request dari branch shadow-pull" > shadow-note.txt

# add & commit
git add shadow-note.txt
git commit -m "add shadow-note.txt untuk testing PR"

# push branch ke remote
git push origin shadow-pull
