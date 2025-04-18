
# 🧭 Navodilo: Dodajanje novih Tiled map v Java igro

Ta dokument opisuje **postopek dodajanja novih map** v igro, ki temelji na LibGDX, uporablja `BaseMap`, `MapFactory` in podpira dodatne Object Layerje.

---

## ✅ 1. Ustvari novo mapo v Tiled (.tmx)

1. Odpri **Tiled Editor**.
2. Ustvari mapo (npr. `lava.tmx`).
3. Dodaj **obvezne Object Layerje**:
    - `start` → vsebuje objekt z imenom `Start`, ki določa začetno pozicijo igralca.
    - `wall` → ovire, ki jih igralec ne more prečkati.
    - `end` → cone za konec igre (zmaga).
    - `next_map` → območja za prehod na novo mapo. *Ime objekta mora biti npr. `forest.tmx`.*

4. Dodaj **neobvezne sloje** (primeri):
    - `lava` → cone, kjer igralec izgubi zdravje.
    - `pickup` → sloj z bonusi (tile layer).
    - `bridgee` → počasna območja (npr. most).

5. Shrani mapo v:
```
assets/tiled/lava.tmx
```

---

## 🧱 2. Ustvari novo Java mapo

1. Ustvari datoteko v `src/io/github/some_example_name/igra/maps/`, npr.:

```
LavaMap.java
```

2. Vsebina mape:

```java
package io.github.some_example_name.igra.maps;

import com.badlogic.gdx.maps.MapObject;
import com.badlogic.gdx.maps.objects.RectangleMapObject;
import com.badlogic.gdx.math.Rectangle;
import io.github.some_example_name.igra.BaseMap;
import io.github.some_example_name.igra.Player;

public class LavaMap extends BaseMap {
    public LavaMap(Player player) {
        super("tiled/lava.tmx", player);
    }

    @Override
    protected void updateCustomLogic(float delta) {
        for (MapObject obj : getLayerObjects("lava")) {
            if (obj instanceof RectangleMapObject) {
                Rectangle rect = ((RectangleMapObject) obj).getRectangle();
                if (rect.overlaps(player.getBounds())) {
                    player.takeDamage(20);
                }
            }
        }
    }

    @Override
    protected float getZoomLevel() {
        return 1.2f;
    }

    @Override
    protected boolean isCameraFollowingPlayer() {
        return true;
    }
}
```

---

## 🏗️ 3. Registriraj mapo v `MapFactory.java`

Odpri `MapFactory.java` in dodaj novo registracijo:

```java
import io.github.some_example_name.igra.maps.LavaMap;

public class MapFactory {
    public static BaseMap createMap(String mapPath, Player player) {
        if (mapPath.endsWith("lava.tmx")) {
            return new LavaMap(player);
        }

        // Primer za ostale mape
        // if (mapPath.endsWith("forest.tmx")) return new ForestMap(player);

        return new DefaultMap(mapPath, player); // fallback
    }
}
```

---

## 🕹️ 4. Poskrbi, da `Player.java` podpira logiko

Dodaj dodatno metodo v `Player.java`, če še ni definirana:

```java
public void takeDamage(int amount) {
    health -= amount;
    if (health <= 0) {
        gameOver = true;
        health = 0;
    }
}
```

---

## 🔧 5. Dodatne metode, ki jih lahko prepišeš za vsako mapo

| Metoda                        | Namen                                                |
|------------------------------|-------------------------------------------------------|
| `getZoomLevel()`             | Nastavi zoom kamere (npr. `1.0f`, `1.5f`)            |
| `isCameraFollowingPlayer()`  | Če kamera sledi igralcu (`true` / `false`)           |
| `updateCustomLogic(delta)`   | Tvoja dodatna logika za objekt layerje itd.          |

---

## 🧪 6. Kako deluje prehod na novo mapo?

1. V `.tmx` mapi dodaj `Object Layer` z imenom `next_map`.
2. Dodaj pravokotnik z imenom, ki je ime naslednje `.tmx` mape, npr. `lava.tmx`.
3. Ko igralec stopi v to območje, se izvede zamenjava mape preko `MainGame.java`.

---

## 📁 Struktura projekta

```
assets/
  └── tiled/
        └── lava.tmx

core/src/
  └── io/github/some_example_name/
        ├── igra/
        │     ├── BaseMap.java
        │     ├── MapFactory.java
        │     ├── Player.java
        │     └── ...
        └── igra/maps/
              ├── LavaMap.java
              └── ...
---