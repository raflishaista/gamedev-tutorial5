Rafli Aditya Shaista
2206083306

1. Objek Baru
Saya mencari suatu aset berupa spritesheet di beberapa sumber seni game koleksi aset gratis, dan menentukan untuk memakai https://opengameart.org/. Spritesheet didownload, dan suatu objek baru dengan base AreaBody2D dibuat. Child note ditambahkan dengan AnimatedSprite2D, dan SpriteFrame dipilih. Di Menu SpriteFrames, spritesheet dipilih, dan, dengan adanya 5 sprite, grid diatur agar memenuhi sprite. Autoplay on Load dipilih untuk animasinya yang dimulai dari awal.

2. SFX baru
Saya mencari sumber aset gratis lagi, namun untuk audio, sekarang menentukan Dova Syndrome dengan url https://dova-s.jp/en/, yang menyediakan BGM dan SFX. AudioStreamPlayer2D digunakan dan dibuat, dan ogg diattach ke Node tersebut. Namun, AudioStreamPlayer2D tersebut diattach ke objek baru sebelumnya, untuk keperluan nanti.

3. BGM baru
BGM baru didapatkan dari sumber baru dengan SFX. AudioStreamPlayer2D untuk BGM, dengan nama BGMPlayer, juga diattach ke objek baru.

4. Interaksi
Dari objek baru, suatu signal baru dibuat, dengan menentukan interaksi jika player menyentuh/masuk objek baru, dengan signal body_entered. Dengan fungsi tersebut, kode dari fungsi ditambahkan, yaitu: "func _on_body_entered(body: Node) -> void:
	if body.get_name() == "Player" or body.get_name() =="Player2":
		queue_free()
	pass ". Dengan adanya deteksi dari objek jika Player masuk, queue_free menentukan objek akan hilang ketika deteksi didapatkan.

5. Audio Feedback
Dari fungsi _on_body_entered tersebut, ditambahkan kode baru yang menentukan SFX dinyalakan ketika fungsi dimulai, yang berarti SFX didengarkan ketika objek hilang dan player menyentuhnya. Kode barunya adalah "if body.get_name() == "Player" or body.get_name() =="Player2":
		var sfx = $SFXPlayer
		sfx.reparent(get_tree().current_scene)
		sfx.play()
		queue_free()
	pass ""
Sfx dimasukkan ke variabel dahulu agar 

6. Audio relatif
BGM player ditempatkan pada objek baru tersebut, sebagai sumber musik, sehingga relativitas disimpan pada objek baru tersebut. Jika player lebih jauh, maka musik akan lebih sulit didengarkan, dan jika lebih dekat maka akan lebih gampang. Musik disimpan pada tiap frame objek ada, pada "func _ready() -> void:
	$BGMPlayer.play()
	pass". Ini didukung dengan nilai attentuation pada BGMPlayer yang tinggi serta max distance yang tinggi, yang akan membuat perbedaan jarak dan volume lebih terdengar. func ready digunakan agar musik dinyalakan satu kali saja. Selain itu, di Player2 ditambahkan camera, agar musik relatif ke kamera dan pemain.

Sumber:

NewObject.tscn: Camp Fire Animation for RPGs (finished) / Author: Zabin and Jetrel / https://opengameart.org/content/camp-fire-animation-for-rpgs-finished

newbgmusic.ogg: かわいい効果音_3 / composed by Make a field Music / https://dova-s.jp/en/se/detail/685

newsoundeffect.ogg: なんでしょう？/ written by KK/ https://dova-s.jp/bgm/detail/710