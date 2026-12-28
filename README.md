# $wire_mam

Корень для кода на языке [wire](https://github.com/b-on-g/wire). Как в MAM: здесь только `.meta.tree` со списком паков, сами паки команда `wire` клонирует при первой сборке, свой код лежит в своём неймспейсе рядом с ними.

## Начать

Нужны `git` и `zig`. Команда `wire` собирается один раз, дальше собирает себя сама:

```sh
git clone https://github.com/b-on-g/wire_mam.git
cd wire_mam
git clone https://github.com/b-on-g/wire.git wire
git clone https://github.com/b-on-g/mam_mol.git mol
npm exec mam@latest bog/build2/start
node bog/build2/start/-/node.js wire/cli
node wire/cli/-/node.js build wire/cmd
cp wire/cmd/-/native ~/.local/bin/wire
```

Свой модуль, например `my/app/app.native.wire`:

```wire
object $my_app {

	action main() {
		print( "hi" )
	}

}
```

```sh
wire build my/app
my/app/-/native
```

Корнем считается ближайшая папка с `.meta.tree` вверх от текущей, модуль указывается от корня. Недостающие паки (`wire`, `bog` и любые, объявленные строкой `pack <имя> git \<url>` в `.meta.tree` или `<неймспейс>/<неймспейс>.meta.tree`) `wire` клонирует сам.
