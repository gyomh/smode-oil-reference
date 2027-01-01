# Smode Oil API — Référence non-officielle

*[English version](README.md)* · *[CLASSES.md](CLASSES.md) : 94 classes (modifiers de texture, masques, générateurs, géométrie 3D) avec chaque réglage simple, sa classe Oil, son défaut et ses choix, lus dans SMODE R15*

> Smode Tech ne publie pas de documentation de l'API Oil/SmodeSDK pour un pilotage externe.
> Tout ce qui suit vient de reverse engineering (introspection live via `dir()` / `Oil.docMe()`)
> et de retours d'usage réels, accumulés en construisant des features avec le
> [pont MCP smode-mcp](https://github.com/gyomh/smode-mcp). Vérifié sur Smode Compose R13 et versions ultérieures.
> Contributions bienvenues — voir CONTRIBUTING en bas de fichier.

## Sommaire
- [Introspection sûre](#introspection-sûre)
- [Règle d'or : configurer avant d'ajouter, jamais après](#règle-dor--configurer-avant-dajouter-jamais-après)
- [Une Compo sans target n'est jamais évaluée par le moteur](#une-compo-sans-target-nest-jamais-évaluée-par-le-moteur)
- [Le piège `.linked`](#le-piège-linked)
- [Résolutions](#résolutions)
- [Pointeurs polymorphes (OwnedPointer)](#pointeurs-polymorphes-ownedpointer)
- [Enums : jamais deviner l'index](#enums--jamais-deviner-lindex)
- [Cartographie de l'arbre projet](#cartographie-de-larbre-projet)
- [Géométrie 3D : GeometryLayer, placement, angles](#géométrie-3d--geometrylayer-placement-angles-confirmé-r15-06102026)
- [Lumières 3D](#lumières-3d-r15-07102026)
- [Verrou et activation (ActivationState)](#verrou-et-activation-activationstate)
- [Matériaux partagés, références, profondeur](#matériaux-partagés-références-profondeur-r15)
- [Composants d'une Surface, banque dans le Show, éléments partagés](#composants-dune-surface-banque-dans-le-show-éléments-partagés-r15-16112026)
- [Caméra de la Compo](#caméra-de-la-compo-r15)
- [Texte (TextLayer)](#texte-textlayer)
- [Parameter banks liées à un Script](#parameter-banks-liées-à-un-script-r15)
- [Vérifier visuellement (hors API)](#vérifier-visuellement-hors-api)
- [Système de Parameters / Links / Cues](#système-de-parameters--links--cues)
- [Timeline (TimelineCue)](#timeline-timelinecue)
- [Modificateurs, générateurs et masques (aperçu)](#modificateurs-générateurs-et-masques-aperçu)
- [Placement 2D des calques, masques et exposure](#placement-2d-des-calques-masques-et-exposure-r15-18-20102026)
- [Particules (R15, 31/10/2026)](#particules-r15-31102026)
- [Masques 3D et effets de rendu](#masques-3d-et-effets-de-rendu-r15-03112026)
- [Cues de fonction](#cues-de-fonction--animation-automatique-sans-la-timeline-principale-r15-03112026)
- [Multiplier un système de particules](#multiplier-un-système-de-particules--élément-partagé-instantiate-rendus-en-points-r15-03112026)
- [Particules : texte en sable, liens de banque](#particules--texte-en-sable-liens-de-banque-lire-les-erreurs-r15-05112026)
- [Shaders ISF à plusieurs vidéos, états de banque, données en texture](#shaders-isf-à-plusieurs-vidéos-états-de-banque-données-en-texture-r15-05112026)
- [Un Script « plugin » : globals partagés, document, vidéos partagées](#un-script--plugin---globals-partagés-document-vidéos-partagées-r15-12112026)
- [Audio réactif](#audio-réactif)
- [Scripts créés par programmation (PythonScriptTool)](#scripts-créés-par-programmation-pythonscripttool)
- [Fichiers 3D importés, textures image et compos de matériau](#fichiers-3d-importés-textures-image-et-compos-de-matériau-r15-08102026)
- [Références de fichiers, Media Directories et relink](#références-de-fichiers-media-directories-et-relink-r15-08102026)
- [Interface web servie par un Script](#interface-web-servie-par-un-script-r15-08102026)
- [Widget Tool (R15, 09/10/2026)](#widget-tool-r15-09102026)
- [Export vidéo depuis un script](#export-vidéo-depuis-un-script-r15-11102026)
- [Découvertes d'un miroir complet de l'arbre (agent du Node Editor)](#découvertes-dun-miroir-complet-de-larbre-agent-du-node-editor-r15-13-16112026)
- [Entrée OSC : liens pilotés par des messages OSC](#entrée-osc--liens-pilotés-par-des-messages-osc-r15-23112026)
- [Un réglage exposé en pourcentage, animé par une cue](#un-réglage-exposé-en-pourcentage-animé-par-une-cue-r15-24112026)
- [Bugs UI connus](#bugs-ui-connus)
- [Instabilités observées](#instabilités-observées)
- [Le pont MCP (rappel)](#le-pont-mcp-rappel)

---

## Introspection sûre

Aucun stub Python (`.pyi`) n'existe : `site-packages/Smode/Oil.py` est un wrapper de ~80 lignes
autour d'extensions compilées dans `Smode.exe`, sans les vraies définitions de classes.

Méthodes fiables, à utiliser dans cet ordre :
1. `obj.getOilClassName()` — nom de classe réel.
2. `dir(obj)` — liste des attributs/méthodes, léger, sans risque connu.
3. `Oil.createObject("NomDeClasse")` dans un `try/except` — testez si une classe existe sans
   avoir à la deviner dans la doc.
4. `Oil.docMe(obj)` — introspection complète documentée officiellement (types, hiérarchie).
   **Fonctionne bien sur un objet isolé** (juste créé, ou lu proprement depuis l'arbre). Éviter
   de l'appeler sur un objet qu'on vient de manipuler dans un append/removeAt risqué (voir
   section instabilités) — pas confirmé comme LA cause d'un crash, mais corrélé une fois.
5. `Map` Oil (ex. `TimelineCue.elementTracks`) : pas d'accès par index entier (`map[0]` lève
   `TypeError`, il attend un objet-clé) — itérer avec `.items()` (retourne des paires clé/valeur
   Python classiques).
   Pas de suppression par clé non plus : un `Map` n'offre que `clear()`, `items()`, `size()`, `isEmpty()`.
6. `Oil.getObject(espace, uniqueIdentifier)` existe (« Get the Oil object of the given uniqueIdentifier
   within the given space ») mais a renvoyé `None` pour tous les formats essayés avec l'adresse d'un
   élément vivant (`"space"` / `"@space"` + `<uuid>` / `@<uuid>` / `{<uuid>}`, R15). Les adresses
   `@space/<uuid>` affichées par `WeakPointer.toString()` changent à chaque session (ce ne sont pas les
   uuid du fichier sauvé). Pas de recherche utilisable pour l'instant.

## Règle d'or : configurer avant d'ajouter, jamais après

Le pattern qui fonctionne de façon fiable et reproductible :

```python
obj = Oil.createObject("MaClasse")
obj.propriete = valeur          # tout configurer ICI
obj.sousObjet.propriete2 = ...
parent.collection.append(obj)   # append en tout dernier
# ne plus JAMAIS toucher `obj` après l'append
```

Deux façons de casser ça, observées concrètement :
- **Re-fetch après append puis accès à une sous-propriété** (ex. `parent.areas[0].placement`)
  → `RuntimeError: Access violation - no RTTI data!`, et une tentative suivante peut carrément
  crasher Smode (connexion HTTP fermée de force). Le vecteur "Owned" semble transférer la
  propriété de l'objet à l'append — la référence Python d'origine devient invalide.
- **Configurer un objet AVANT append, puis le relire après** (ex. `VideoOutput.label`,
  `.outputDevice.deviceName/.factory`) : les valeurs configurées ne tiennent PAS toujours —
  vues revenues à des défauts (`"Video Output 1"` / `"Remote Video Output"`) après append dans
  `pipeline.outputs`. Confirmé sur les objets liés au moteur (`engine.*`) ; pas reproduit sur les
  objets de scène (Compo/GeometryLayer/AffineCamera — ceux-là gardent bien leur config après
  append). Donc cette règle est solide pour l'arbre de scène, à re-vérifier au cas par cas côté
  `engine.*`.

## Une Compo sans target n'est jamais évaluée par le moteur

Règle générale, indépendante du cas Timeline/Link où elle a été découverte (détails et exemple
complet dans la section [Timeline (TimelineCue)](#timeline-timelinecue)) : une `Compo` embarquée
via un `TextureLayer` (`compoLayer.generator = compo`) dont le `TextureLayer.renderer.target`
n'a **jamais été assigné à une destination de rendu** (typiquement une `ContentMap`, dans
`script.project.pipeline.contentMaps`) n'est **pas évaluée par le moteur** — ni son rendu visuel,
ni ses `Link`s, ni ses `Script`s "At Every Update" internes, **même si tout le reste est
structurellement correct**. Ce qui ressemblait à répétition à des bugs "objet construit par
script qui ne s'active pas" (Links inertes notamment) venait en réalité de là. Réflexe pour tout
script qui construit une Compo destinée à un comportement live (pas seulement statique) :

```python
contentMaps = script.project.pipeline.contentMaps
if len(contentMaps) > 0:
    compoLayer.renderer.target.set(contentMaps[0])
```

Assigner le target dès la construction (avant d'ajouter du contenu qui doit être live dedans,
même logique que la règle Timeline-avant/après-insertion) suffit ; aucune action manuelle
supplémentaire n'est nécessaire ensuite.

## Le piège `.linked`

Toute taille/résolution 2D a un flag `.linked` (Boolean), **True par défaut**, qui force
silencieusement `width == height` (ou X == Y) dès qu'on modifie une seule des deux valeurs —
**aucune erreur**, juste un résultat visuel faux. Toujours :

```python
obj.size.linked = False   # AVANT
obj.size.width = 1000.0
obj.size.height = 200.0
```

Concerné : `Canvas2dSize` (placement/scale), `Size3d(PositiveMeters)` (géométrie 3D — **a aussi
un `.linked`, True par défaut** : sur un `BoxGeometryGenerator`, `size.x = 1.0; size.y = 0.1;
size.z = 0.1` donne 0.1 / 0.1 / 0.1 sans erreur, corrigé en mettant `size.linked = False` AVANT ;
corriger après coup sur un objet déjà appended fonctionne), `InheritableImageResolution`,
`ImageResolution`, `CheckerBoardTextureGenerator.size/.balance`.

Générateur de couleur unie (layer "Uniform" dans l'UI) : `UniformTextureGenerator` — `.color`
est un `HsvColor` (`.red`/`.green`/`.blue`/`.hue`/`.saturation`/`.value`/`.alpha`, chacun un
`Percentage` avec `.get()`/`.set()`). À assigner à `TextureLayer.generator` (pas `"Uniform"` tout
court, ce nom n'existe pas comme classe Oil).

## Résolutions

Deux classes différentes selon le contexte :
- `InheritableImageResolution` (Compo.rasterizer, ContentArea.resolution, ContentMap.rasterizer/
  rootArea.resolution) : a un `.preset` (enum `ImageResolutionPreset`, classe wrapper avec
  `.get()`/`.set()`, PAS assignable par `=` direct — `obj.preset = 40` lève
  `TypeError: invalid 'preset' variable type: expected ImageResolutionPreset, not <class 'int'>`)
  qui démarre à **41 = "Inherited"** — dans cet état, `.width`/`.height` sont **totalement
  ignorés** (l'UI affiche "Inherited" même si width/height ont été explicitement réglés), la
  résolution vient du parent. Il faut `.preset.set(40)` ("Custom...") AVANT de fixer width/height.
  Si les valeurs custom correspondent pile à un preset nommé (ex. 1280x720 = "HD 720"), `.preset`
  se réaffiche automatiquement avec ce nom — cosmétique uniquement, les valeurs restent bonnes.
- `ImageResolution` (device NDI, etc.) : pas de notion "Inherited", `.width`/`.height` directs
  (avec `.linked` quand même).

Piège classique : régler la résolution d'un générateur interne (ex. `GradientTextureGenerator.
resolution`) en pensant que ça change la taille de la Compo affichée à l'écran — non, ça ne pilote
que l'échantillonnage interne de CE générateur. La vraie taille vient toujours de
`Compo.rasterizer.resolution`.

## Pointeurs polymorphes (OwnedPointer)

Certaines propriétés sont des `OwnedPointer(BaseClass)` — nulles/non instanciées tant qu'on n'y
assigne pas explicitement un objet concret :
- `GeometryLayer.generator` (`OwnedPointer(GeometryGenerator)`), `.renderer`
  (`OwnedPointer(GeometryRenderer)`)
- `AffineCamera.placement`, `ContentArea.placement` (`OwnedPointer(Placement2d/3d)`)

```python
cube.generator = Oil.createObject("BoxGeometryGenerator")   # assignation directe, pas .set()
cube.renderer = Oil.createObject("SurfaceGeometryRenderer")
```

`VideoOutput.outputDevice` n'est PAS un pointeur owned vers un device concret mais un
`VideoOutputDeviceSelector` (champs `deviceName`/`factory`/`hostName`/`preferredAddress`) — un
sélecteur par nom, pas une instance directe.

## Enums : jamais deviner l'index

Le même nom de propriété peut référencer des enums **différents** selon la classe porteuse.
Toujours vérifier `prop.getOilClassName()` avant de fixer un index. Valeurs confirmées :

| Enum | Valeurs connues |
|---|---|
| `BlendingMode` (effets/renderer) | 10=screen, 12=linearDodge, 0=passThrough... |
| `TextureMaskBlendingMode` (masques) | 0=add, 1=remove, 2=multiply, 3=replace |
| `PixelateMode` | 0=downscaleFactor, 1=numPixelsWidth, 2=numPixelsHeight (`.value` reste un simple `Real` quel que soit le mode — régler `.mode` AVANT `.value`) |
| `NoiseFunctionShapeType` | 0=simplexNoise (défaut), 1=perlinNoise |
| `CuePlayParameters.launchMode` | 0=manual, 1=restartWithActivation, 2=restartWithIntensity, 3=playWithIntensity |
| `PythonScriptLaunchMode` | 0=manual, 1=atPreload, 2=atActivation, 3=atParameterChange, 4=atEveryUpdate, 5=atDeactivation, 6=atUnload |
| `FunctionWrapMode` | 0=clamp, 1=repeat, 2=mirroredRepeat |
| `ProResProfile` (export vidéo) | 0=proxy, 1=lt, 2=standard (défaut), 3=hq, 4=profile4444, 5=profile4444xq |
| `ProResColorSpace` | 0=limitedRange601 (défaut), 1=fullRange601, 2=limitedRange709, 3=fullRange709, 4=limitedRange2020, 5=fullRange2020 |
| `H264Profile` | 0=baseline, 1=main, 2=high (défaut) |
| `NvencPreset` | 0..6 = p1..p7 (défaut p7) |
| `AmfQualityPreset` / `H264Quality` | 0=speed, 1=balanced, 2=quality (défaut) |
| `FFMPEGHapProfile` | 0=hap (défaut), 1=hapAlpha, 2=hapQ |
| `HapProfile` (encodeur GPU / Squish) | 0=hap (défaut), 1=hapAlpha |
| `HapEncoderQuality` | 0=localGPU, 1=squishLow, 2=squishMedium (défaut), 3=squishHigh |
| `MJPEGProfile` | 0=profile422 (défaut), 1=profile444 |
| `FFMPEGPCMComponentType` | 0=pcm_alaw, 1=pcm_f32be, 2=pcm_f32le (défaut), 3=pcm_f64be, 4=pcm_f64le, 5=pcm_mulaw, 6=pcm_s8, 7=pcm_s8_planar, 8=pcm_s16be, 9=pcm_s16be_planar, 10=pcm_s16le, 11=pcm_s16le_planar, 12=pcm_s24be, 13=pcm_s24daud, 14=pcm_s24le, 15=pcm_s24le_planar, 16=pcm_s32be, 17=pcm_s32le, 18=pcm_s32le_planar, 19=pcm_u8, 20=pcm_u16be, 21=pcm_u16le, 22=pcm_u24be, 23=pcm_u24le, 24=pcm_u32be, 25=pcm_u32le, 26=pcm_s64be, 27=pcm_s64le |

**Lister les valeurs d'un enum natif** (R15, 18/10/2026) : une `Enumeration` n'a aucune méthode qui liste ses
valeurs (`getNumVariables()` = 0) et `set()` n'accepte qu'un entier. Sur un objet jetable (par exemple un exporteur
créé par `Oil.createObject`, jamais ajouté nulle part), `set(i)` pour i = 0, 1, 2... puis `toString()` donne chaque
valeur. **Au-delà de la dernière valeur, `set()` n'échoue pas** : `toString()` renvoie alors le nombre lui-même
(`"6"`) — arrêtez-vous à la première valeur qui n'est que son propre indice. Remettez ensuite l'indice de départ
avec `set()`.

`Oil.CustomEnumeration(("a","b"), 0)` documenté officiellement **ne fonctionne pas**
(`AttributeError`). Fix : déclarer `x: Oil.createObject("CustomEnumeration")` vide, peupler dans
le corps du script avec des `CustomEnumerator` (`.label`=texte, `.value`=int) via
`.enumerators.append(...)`, protégé par `if len(script.x.enumerators) == 0`. **R15 (07/10/2026) :
l'attribut s'appelle `enumerators` (`OwnedVector(CustomEnumerator)`) ; les anciens noms
`elements` / `CustomEnumerationElement` n'existent plus** (`AttributeError` / `unknown Oil type
name`). `.set()/.get()` utilisent le label (string), contrairement aux enums natifs qui utilisent
un entier. Alternative plus simple si un simple booléen suffit : `Oil.Boolean` évite tout ce bug.

**Liste remplie dès la compilation (R15, 08/10/2026)** : la déclaration accepte une expression quelconque ;
une lambda qui crée, remplit et pré-sélectionne l'énumération évite la liste vide jusqu'au premier Execute
(testé : compilation neuve et recompilation par-dessus une ancienne déclaration vide) :
```python
mode: (lambda e: ([e.enumerators.append((lambda n: (setattr(n, "label", lab), setattr(n, "value", i), n)[2])(
    Oil.createObject("CustomEnumerator"))) for i, lab in enumerate(("Relocate", "Consolidate"))],
    e.set("Relocate"), e)[2])(Oil.createObject("CustomEnumeration"))
```
(à écrire sur une seule ligne dans le Script).

Enum `Placement3dTargetAxis` (`placement.target.axis`, lisible via `.toString()`) : 0 = xPos,
1 = xNeg, 2 = zPos (défaut), 3 = zNeg ; 4 et 5 ne sont pas valides (valeurs testées sur un objet
jetable non ajouté à la scène).

## Cartographie de l'arbre projet

```
script.project
├── masterScene.layers[]           # scène principale, calques (TextureLayer, GeometryLayer...)
├── pipeline
│   ├── contentMaps[]              # ContentMap (mapping écran/zones) — PAS un TextureGenerator,
│   │                               # ne rentre pas dans un TextureLayer.generator
│   ├── outputs[]                  # VideoOutput (OwnedVector(VideoOutput)), relie une source du
│   │                               # pipeline à un outputDevice via VideoOutputDeviceSelector
│   ├── channels[]                 # OwnedVector(ChannelV9), abstrait, sous-classes non identifiées
│   └── virtualScreens[]
└── topology

Compo                                # pas de .masterScene : les layers sont directs
├── layers[]                         # OwnedVector(Layer), comme masterScene.layers
├── rasterizer.resolution            # InheritableImageResolution (piège Custom/Inherited)
└── mainAnimation                    # MainAnimationOwnedPointer, ex. TimelineCue

engine                              # niveau système, PAS projet (partagé entre projets ouverts)
├── configuration.timing.requestedFrameRate  # VideoTimeBase (.p/.q) — frame rate global
├── devices.devices[]               # OwnedVector(Device) — matériel détecté (storage, capture,
│                                    # audio...) + `deviceConfigurationDirty` (Trigger) pour forcer
│                                    # un rescan. ATTENTION : un objet ajouté manuellement ici
│                                    # disparaît après un trig() de deviceConfigurationDirty
│                                    # (rebuild depuis la source de vérité réelle, pas depuis nos
│                                    # ajouts ad-hoc)
└── configuration
    ├── videoOutputs[]              # VideoOutputDeviceConfiguration — NON confirmé comme le
    │                                # binding réel du panneau Preferences > Engine > Video
    │                                # Outputs (testé vide alors qu'une ligne existait à l'écran :
    │                                # emplacement réel encore NON localisé, à creuser)
    ├── graphicsWindows[]           # config fenêtres/affichage, pas les video outputs
    └── configurations              # NamedObjectMap, presets de config (pas exploré en détail)
```

**Afficher une Compo dans une ContentMap** : PAS via `ContentMap.currentCamera` (fausse piste — ce
`WeakPointer(CameraV9)` existe bien mais n'est pas le mécanisme d'affichage standard ; laisser
`.reset()`/vide). Le vrai mécanisme, visible dans le panneau UI des layers comme une colonne
"target" (qui remplace le blend mode "Normal" pour les layers top-level) : le **renderer** du
TextureLayer qui enveloppe la Compo a une propriété `target` (`SceneTargetWeakPointer`) à pointer
vers la `ContentMap` (directement, pas besoin de `.rootArea` ici — contrairement à
`VideoOutput.source`) :
```python
compoLayer = Oil.createObject("TextureLayer")
compoLayer.generator = compo          # la Compo a afficher
parentScene.layers.append(compoLayer) # renderer par defaut = SingleTextureRenderer

compoLayer.renderer.target.set(cm)    # cm = la ContentMap (deja appended dans pipeline.contentMaps)
```
Un layer avec un `target` non résolu s'affiche en rouge avec `<Missing Target>` dans l'UI —
symptôme fiable pour repérer un layer censé alimenter une ContentMap mais mal câblé.

**LIMITE MAJEURE CONFIRMÉE (2026-07-10)** : `renderer.target.set(cm)` via le pont MET À JOUR la
valeur (relecture immédiate via `.get()` confirme le bon pointeur, pas d'erreur), **mais ne
déclenche PAS le rendu réel**. Testé sur 3 ContentMaps différentes (2 créées par script, 1 créée
entièrement à la main dans l'UI par Guillaume) : dans les 3 cas, `set()` via script laisse
l'aperçu de la ContentMap noir/vide, alors que **re-sélectionner manuellement la MÊME valeur dans
le dropdown UI fait apparaître le rendu immédiatement**. Contrairement au bug des Links
"Disconnected" (fixable en fermant/rouvrant le projet), **fermer/rouvrir le projet ne corrige PAS
celui-ci** — confirmé en conditions réelles. Conclusion : `.set()` sur un `SceneTargetWeakPointer`
change la donnée mais ne déclenche pas la notification interne qui active le pipeline de rendu ;
seule une interaction UI directe (re-sélection dans le dropdown) semble le faire. Workaround
actuel : le script peut préparer/câbler la valeur (utile pour du câblage en masse), mais un passage
manuel dans l'UI reste nécessaire pour activer réellement chaque target. Aucune méthode
alternative trouvée à ce jour (pas de `.trig()`/`.refresh()` déclencheur identifié sur
`ContentMap`, `TextureLayer`, ou `SingleTextureRenderer`).
**Mise à jour (R15, 20/11/2026) : `renderer.target.set(cm.rootArea)` rend tout de suite.** Un `TextureLayer` ajouté au Show
par script ne dessinait rien (barre d'état : `<calque> → Single Target is not specified`) jusqu'à
`layer.renderer.target.set(script.project.pipeline.contentMaps[0].rootArea)` : le viewport l'a montré à l'image suivante, sans
passage dans l'interface. `layer.renderer.target.set(autreCalque.renderer.target.get())` a laissé la cible vide (`toString()`
`''`) : passer la `ContentArea` elle-même. `frameProfileRendered` lit `false` sur des calques à l'écran : pas un signe de rendu.

**Relier une ContentMap à un VideoOutput** : `VideoOutput.source` est un `PipelineSourceWeakPointer`
qui refuse une `ContentMap` directement (erreur Smode, popup UI :
`"Wrong target type for pipeline source pointer: it should point to either a Content Area or a
Video Rasterizer"` — pas remontée comme exception côté pont, seulement visible dans l'UI). Il
faut pointer vers sa `ContentArea` (`cm.rootArea`, pas `cm`) :
```python
outputVideo.source.set(cm.rootArea)   # pas outputVideo.source.set(cm)
```

**Zones, cibles des calques et Processors** (R15, 14/10/2026, lu sur un projet de spectacle) :
- Les zones d'une ContentMap sont `cm.rootArea.areas` (`ContentArea`, nommées par `.label`, ex. `SCREEN 01`).
- Le `renderer.target.get()` d'un calque peut être l'une de ces zones ou la map entière (`cm.rootArea`) : retrouver
  le propriétaire avec `target.isChildOf(zone)` / `target.isChildOf(cm)` (vrai aussi pour l'élément lui-même).
- `pipeline.processors` contient des `ProcessorCompo` (une compo : `layers`, `rasterizer`, `mainAnimation`...). Un
  Processor regroupe ou isole des parties du pipeline, dans n'importe quelle combinaison : une zone, plusieurs
  zones, une ou plusieurs Content Maps entières, des zones prises dans différentes Content Maps... Chaque source est
  un `TextureLayer` dont le générateur est un `PipelineTextureGenerator` avec `.source` (`PipelineSourceWeakPointer`)
  sur une zone ou une map (`toString()` = ex. `SCREEN 01+02 -> SCREEN 01`), placé dans le cadre propre du Processor.


**ContentMap / zones** (`pipeline.contentMaps`) :
```python
cm = Oil.createObject("ContentMap")
cm.rasterizer.resolution.preset.set(40)   # 40=Custom, sinon reste sur Inherited (41) et ignore width/height
cm.rasterizer.resolution.linked = False
cm.rasterizer.resolution.width = 3000
cm.rasterizer.resolution.height = 200
cm.rootArea.resolution.preset.set(40)
cm.rootArea.resolution.linked = False
cm.rootArea.resolution.width = 3000
cm.rootArea.resolution.height = 200

zone = Oil.createObject("ContentArea")
# resolution NON touchee : reste sur le defaut Inherited (preset=41) -- voir note ci-dessous,
# c'est le SCALE qui definit la taille finale d'une sous-zone, pas la resolution
zone.placement.scale.size.linked = False
zone.placement.scale.size.width = 0.5    # fraction du parent (50% de la largeur de rootArea)
zone.placement.scale.size.height = 1.0   # 100% de la hauteur
zone.placement.position.x = 0.25         # centre de la zone, fraction 0-1 du parent
zone.placement.position.y = 0.5
cm.rootArea.areas.append(zone)    # configurer AVANT, append en dernier — jamais retoucher après

script.project.pipeline.contentMaps.append(cm)
```

**Resolution vs Scale sur une sous-`ContentArea`** : contrairement au `rootArea`/`rasterizer` de
la `ContentMap` elle-même (où `.resolution.preset` DOIT passer à 40=Custom pour un pixel size
explicite, voir plus haut), une **sous-zone** (`ContentArea` ajoutée à `.areas`) doit rester en
`.resolution.preset` par défaut (**41 = Inherited**) — ne pas y toucher. La taille finale en
pixels de la sous-zone est déterminée par **`.placement.scale.size`** (fraction du parent, ex.
`0.5` = 50% de la largeur du parent) : `resolution.width` affiché dans l'UI pour une zone Inherited
n'est qu'une valeur EXTRAITE/calculée (parent × scale), pas une valeur à régler soi-même. Confirmé
en inspectant une `ContentArea` créée manuellement dans l'UI par Guillaume : `resolution.preset=41`,
`scale.width=0.5`, `scale.height=1.0`.

**Unités de `Canvas2dPosition`/`Canvas2dSize`** : fractions normalisées 0.0–1.0 (PAS des pixels),
confirmé en lisant les défauts d'une `ContentArea` fraîche (`position=(0.5, 0.5)`,
`anchor=(0.5, 0.5)`, `scale.size=(1.0, 1.0)` = 100%). `position` représente où se place le point
d'ancrage (`anchor`) DANS le repère 0–1 du parent — avec l'ancrage par défaut au centre (0.5,0.5),
`position=(0.5, 0.5)` = zone centrée occupant tout le parent. Pour poser côte à côte N zones de
largeur égale, régler `scale.width = 1.0/N` (scale, pas resolution) et calculer le centre de
chaque zone en fraction du parent : `position.x = (i + 0.5) / N`. Erreur classique : passer des
valeurs "façon pixels" (ex. `960.0` au lieu de `0.75`) → accepté sans erreur mais interprété comme
une fraction énorme (`960.0` devient `96000%` dans l'UI), zone hors cadre.

Piège annexe : modifier `.placement.scale`/`.position`/`.resolution` sur une `ContentArea` déjà
**appended** (re-fetch après coup) retombe dans le pattern crash-prone documenté plus haut — en
cas d'erreur de valeur après append, préférer `areas.clear()` + recréer les zones proprement
plutôt que corriger les objets existants en place.

## Géométrie 3D : GeometryLayer, placement, angles (confirmé R15, 06/10/2026)

- **Les angles Python sont en RADIANS** (`placement.orientation.z = math.radians(90)`), pas en
  degrés. Piège silencieux : écrire `77.5` donne 77.5 rad modulo 2π (≈123°), sans erreur. Vérifié en
  relisant `layer.worldMatrix` (`m.x.x.get()`, `m.x.y.get()` = axe X monde, `m.w.x/.y/.z` = position).
- `GeometryLayer` : `generator` (`OwnedPointer(GeometryV9Generator)` : `BoxGeometryGenerator`
  `.size`, `SphereGeometryGenerator` `.radius`, `CylinderGeometryGenerator`), `renderer`
  (`SurfaceGeometryRenderer`), `placement` (`PositionOrientationSize3dPlacement`, déjà instancié) :
  `anchor` (x/y/z Meters), `position` (x/y/z Meters), `orientation` (`EulerAngles` : x/y/z Angle +
  `order` + `axisAngle`), `target` (`Placement3dTarget` : `axis`, `targetObject`, `upVector` =
  look-at natif), `size` (`Size3d(Real)`). Pas de hiérarchie parent/enfant entre `GeometryLayer`
  (pas de `.layers`) ; `GroupLayer` n'a qu'un `Placement2d`.
- **Aucune classe IK / Bone / Skeleton / Constraint dans Smode** (`createObject` échoue ; les
  mots-clés n'existent que dans les importeurs FBX / Assimp / NatNet). Un IK se calcule à la main.
- **Écrire un placement depuis un Script « At Every Update » fonctionne** (≈1900 exécutions sans
  erreur, lecture/écriture de `layer.placement.position.x = v` sur des layers déjà appended, aucun
  crash). Dans un `PythonScriptTool` placé dans `compo.tools`, `script.parentElement` est la
  **Compo** (`.layers`), pas la scène. Retrouver les layers par label :
  `{str(l.label.get()): l for l in (comp.layers[i] for i in range(len(comp.layers)))}`.
- Le projet ouvert est `script.project` (`.masterScene`, `.pipeline`) ; `engine.content.
  customContent` est toujours vide, ne pas y chercher le projet.
- Exemple complet (rig IK/FK de N bones, poignées, banks) : dépôt [smode-ik-rig](https://github.com/gyomh/smode-ik-rig).
- `PlaneGeometryGenerator` : `size.width/height` (`Size2d`, pas `.x/.y`), `anchor` (`Canvas2dPosition`, 0,5
  = centre) ; **le plan naît couché dans le plan XZ (normale = Y local)** : pour le dresser face à +Z,
  rotation `orientation.x = -π/2` (colonnes `[[1,0,0],[0,0,1],[0,-1,0]]`).
- `CircleGeometryGenerator` = **contour seulement** : rendu en surface → erreur UI « Surface No Triangles
  information in geometry » ; à rendre avec `ThickLinesGeometryRenderer` (`map` = `UniformTextureGenerator`
  dont `.color` règle la couleur du trait ; `thickness` en px). `SphereGeometryGenerator.precision` =
  `Precision2d` (`.uniform = False` avant de régler `.x/.y`). `CapsuleGeometryGenerator` : axe Y, pivot à la base.
- **Les générateurs de `GeometryLayer` (R15, 14/11/2026)**, tous créés par `Oil.createObject` sur `GeometryLayer.generator` :
  maillages `PlaneGeometryGenerator`, `BoxGeometryGenerator`, `CapsuleGeometryGenerator`, `CylinderGeometryGenerator`,
  `GeosphereGeometryGenerator`, `SphereGeometryGenerator`, `TorusGeometryGenerator` ; courbes `CircleGeometryGenerator`,
  `FunctionSplineGeometryGenerator`, `HelixGeometryGenerator`, `KnotGeometryGenerator`, `RectangleGeometryGenerator`,
  `SegmentGeometryGenerator`, `StarGeometryGenerator`, `TextGeometryGenerator` ; points `GridPointsGeometryGenerator`,
  `ParticlesGeometryGenerator`, `RandomPointsGeometryGenerator` ; autres `GroupGeometryGenerator`,
  `StageDisplayGeometryGenerator`, `TrackingSystemGeometryGenerator`. Renderers : `SurfaceGeometryRenderer` (maillages),
  `ThickLinesGeometryRenderer` (`thickness` px, `map`), `TubeLinesGeometryRenderer` (`radius`), `SimplePointsGeometryRenderer`
  (`size` px, `map`), `BallPointsGeometryRenderer` (`ballsRadius`). Les courbes veulent un renderer de lignes, les points un de points.
- **Rendu Sprites (`SpritePointsGeometryRenderer`) sur n'importe quel générateur** (vu sur un `CircleGeometryGenerator`) :
  une image sur chaque point. `maps` est un `OwnedVector(TextureGenerator)` (pas de propriété `map`), une entrée à la création
  (`ImageFileTextureGenerator` « Standard Pack/Texture/Particle/Dot White b.png ») ; changer : `maps.removeAt(0)` puis
  `append` / `insert`. Une entrée peut être un `ReferenceTextureGenerator` vers un `SharedElement(TextureGenerator)` (une Compo
  partagée sert de sprite) : c'est un usage du SharedElement, à compter quand on cherche les orphelins. Pas de couleur
  propre (elle vient de l'image). `size.sizeType` : 0 `objectSpace` (mètres, `size.objectSpaceSize.width/height`), 1
  `screenSpace` (pixels, `size.screenSpaceSize`) ; planche : `sprites.numSpritesPerRow` / `numSpritesPerColumn`. À la
  création : 0,1 m, 10 px, `blendingMode` 2 (normal), `autoIlluminate` 1, `placements.verticalFlip` True.
- **Une courbe ou un nuage de points n'a pas de triangles** : un `SurfaceGeometryRenderer` n'y dessine rien (cercle, hélice, étoile, texte 3D...).
- **`size.linked` contre `precision.uniform`** : `size.linked` (Size3d) ne fait que lier les champs de l'interface ;
  `Precision2d/3d.uniform` IMPOSE une seule valeur à tous les axes (x = y = z). Pour garder un rapport entre axes, laisser
  `uniform` à False et calculer les valeurs soi-même.
- **Formes, textes, géométrie partagés** : en plus de `SharedElement(TextureGenerator)` et `SharedElement(GeometryV9Generator)`,
  il existe `SharedElement(ShapeGenerator)` et `SharedElement(TextGenerator)`, avec `ReferenceShapeGenerator` /
  `ReferenceTextGenerator` sur les calques (`referencer.address.location = 0`,
  `elementPointer.set(se.getVariableByName("content"))`, `shared = True`). **`SharedElement(Light)` n'existe pas**
  (`createObject` échoue) : les lumières ne se partagent pas ainsi.
- **Formes 2D par classe** : `RectangleShapeGenerator`, `CircleShapeGenerator`, `NSidesShapeGenerator` (`sides`),
  `StarShapeGenerator` (`points`, `innerRadius`, `twist`), `LineShapeGenerator` (`segment.begin` / `segment.end`),
  `TextShapeGenerator` (`text`, `font.name`, `font.size`). Dans un `GroupShapeGenerator`, chaque sous-forme a ses couleurs via un
  `FillColorShapeModifier` / `EdgeColorShapeModifier` (`.color.color`, un `HsvColor`) dans ses modifiers.
- `NullLayer` : **invisible et non sélectionnable dans le viewport** (seulement dans l'arbre) ; pour une
  poignée cliquable, utiliser une vraie géométrie (plan).
- `Group3dLayer` : `worldMatrix` lisible (colonnes `m.x/.y/.z/.w`, vaut 0 avant la 1re évaluation) ;
  un calque hors du groupe ne suit pas sa transformation sauf si le script l'applique.
- Matrice monde : `layer.worldMatrix` → `m.x.x.get()`... ; rotation = colonnes normalisées.

## Lumières 3D (R15, 07/10/2026)

- Classes instanciables avec `Oil.createObject` et ajoutées **directement à `layers`** (pas de
  `LightLayer` / wrapper) : `SpotLight`, `PointLight`, `DirectionalLight`, `AmbientLight`.
  `AreaLight` est abstraite (`cannot instantiate abstract class`).
- Attributs communs : `intensity` (`Percentage`), `diffuse` (`LightComponentParameters` : `.color`
  `HsvColor`, `.level`, `.enable`), `specular` (`.color`, `.level`, `.shininess`, `.enable`),
  `placement` (`PositionOrientationSize3dPlacement`, comme un `GeometryLayer`), `visibilityScope`
  (`LightVisibilityScope`, défaut 0 = `compoAndSubCompos` : **une lumière dans un `Group3dLayer`
  éclaire toute la compo**, pas seulement le groupe), `volumetric`, `activation`.
- Spécifiques : `SpotLight` (`attenuation`, `radialAttenuation` = `FalloffFunction(PositiveAngle)` avec
  `.interval` / `.exponent`, `color`, `backgroundColor`), `PointLight` (`radius`, `attenuation`,
  `areaNoise`, `areaNumSamples`, `directionalMap`), `DirectionalLight` (`shadowParameters`).
  `AmbientLight` n'a que les attributs communs.
- **Viser un point** : `light.placement.target.targetObject.set(layer)` (`WeakPointer(Layer)`, un
  `NullLayer` convient) + `placement.target.axis` (enum, voir « Enums »). **Un Spot émet vers son
  -Z local** alors que le défaut `axis = zPos (2)` aligne le +Z vers la cible : sans `axis.set(3)`
  (zNeg) la lumière éclaire à l'opposé. Vérification par script : avec zNeg, la colonne `z` de
  `worldMatrix` a un produit scalaire positif avec la position de la lumière (elle pointe à
  l'opposé de la cible). Position sphérique autour de la cible : `x = d·cos(el)·sin(az)`,
  `y = d·sin(el)`, `z = d·cos(el)·cos(az)` (azimut 0 = côté +Z, +90° = +X).
- Intensité / couleur / activation se modifient après l'`append` sans problème (mise à jour en place
  d'un rig existant depuis un Script). Exemple complet : dépôt [smode-light-setup](https://github.com/gyomh/smode-light-setup).

## Verrou et activation (ActivationState)

- `layer.editable` (cadenas du calque : non sélectionnable dans le viewport), `layer.activation`
  (œil : inactif = hors rendu) et `solo` sont des **`ActivationState`**.
- **`.set()` prend un BOOLÉEN** (`True` = actif / modifiable, `False` = inactif / verrouillé). Y passer
  un entier est lu comme « vrai » et ne change rien (silencieux). `.get()` renvoie 0 (actif) ou 2
  (inactif) ; `.toString()` donne `'active'` / `'inactive'`.
- **Ne pas faire** : `Oil.createObject('ActivationState')` ni `dir()` sur une de ces variables → plantage
  complet de Smode (observé). Lire/écrire la valeur d'un objet existant est sûr.
- Un `MaterialBank`, un `ParameterBank`, un calque texte se verrouillent de la même façon
  (`obj.editable.set(False)`), avant ou après l'`append`.

## Matériaux partagés, références, profondeur (R15)

- `Group3dLayer.tools` accepte un `MaterialBank` (`Oil.createObject('MaterialBank')`) dont `.materials`
  est un `OwnedVector(GeometryLayerUser)` : on y met un `SurfaceGeometryRenderer` (le matériau, `label`
  = son nom). Réglages utiles : `side` (0 front, 1 back, 2 both), `autoIlluminate`, `depthBuffer.test` /
  `.write`, `components[0]` = `DiffuseSurfaceComponent` (`map` = n'importe quel `TextureGenerator`, dont
  une `Compo` 1024² à fond transparent contenant un `ShapeLayer` → icône vectorielle ; `masks` =
  `GeometryMask`). Un nouveau `SurfaceGeometryRenderer` a 2 composants (Diffuse + Specular).
- **Référencer un matériau depuis un calque** (`layer.renderer = ...`) :
  ```python
  r = Oil.createObject('ReferenceGeometryLayerUser')
  ad = r.referencer.address
  ad.directPointer.set(material)      # l'objet matériau lu dans bank.materials[j]
  ad.location.set(1)                  # 1 = pointeur direct ; la valeur par défaut 0 donne
                                      # « Unspecified reference » et le calque disparaît
  layer.renderer = r
  ```
  `ad.target.get()` n'est non-None que quand la référence est résolue. **Une référence garde un état en
  cache** : après modification du matériau (ex. `depthBuffer.test`), faire
  `layer.renderer.referencer.reloadInstance.trig()` sur chaque calque qui le référence, ou recréer la
  référence. Une référence posée depuis l'extérieur du groupe qui contient le bank peut signaler
  « No direct pointer ».
- Un plan **tourné face à la caméra coupe les autres plans** : le test de profondeur cache la moitié
  qui passe derrière (poignée « coupée en L »). Pour une poignée toujours visible : matériau avec
  `depthBuffer.test = False` + `reloadInstance` sur les références.
- `SphereGeometryMask` (dans `components[0].masks`) a rendu le plan invisible dans nos essais ; la façon
  fiable de dessiner un cercle/icône sur un plan est une texture avec alpha (Compo + ShapeLayer).
- Création d'un matériau par script (aucun appel UI) : voir `make_icon_material` dans les scripts de [smode-ik-rig](https://github.com/gyomh/smode-ik-rig)
  (`GroupShapeGenerator.shapes` ← `LineShapeGenerator` avec `segment.begin/end` en coordonnées 0-1 ;
  `DefaultShapeRenderer` : `fill.enabled`, `stroke.enabled/.color/.thickness` en pixels de la texture).

## Composants d'une Surface, banque dans le Show, éléments partagés (R15, 16/11/2026)

- **Les composants d'un `SurfaceGeometryRenderer`** (`components`, après le `DiffuseSurfaceComponent` toujours
  présent), tels que l'interface les propose, avec leurs variables propres (toutes ont `level` et `masks`) :

  | Classe | Variables | Note |
  |---|---|---|
  | `DiffuseSurfaceComponent` | `map`, `scale`, `wrapModes`, `useTextureOpacity`, `blendingMode` | la texture de base |
  | `SpecularSurfaceComponent` | `map`, `scale`, `wrapModes`, `shininess` (80) | reflets des lumières |
  | `AlphaSurfaceComponent` | `map`, `scale`, `wrapModes`, `colorSelector` (`ChannelColorSelector`) | transparence par texture |
  | `EnvironmentSurfaceComponent` | `map` (`DirectionalMapGenerator`), `blendingMode`, `reflectance`, `useEnvironmentOpacity`, `chromaticDispersion` | reflet d'environnement |
  | `HeightBumpSurfaceComponent` | `map`, `scale`, `wrapModes`, `intensity` (1), `colorSelector` | relief par hauteur |
  | `NormalBumpSurfaceComponent` | `map`, `scale`, `wrapModes`, `intensity` (0.5), `rgbInversion` | relief par normales |
  | `CheckerBoard3dSurfaceComponent` | `cubeSize` (0.1), `positionOffset`, `orientationOffset` | damier dans l'espace, sans map |
  | `VertexInfoColorSurfaceComponent` | `blendingMode`, `colorMode` | couleur des sommets, sans map |

  `map` d'un composant = n'importe quel `TextureGenerator` (`ImageFileTextureGenerator`, `UniformTextureGenerator`,
  un générateur, un `ReferenceTextureGenerator` vers un élément partagé) ; `map = None` est accepté. Un nouveau
  `SurfaceGeometryRenderer` naît avec Diffuse + Specular : `components.removeAt(1)` pour une surface nue.
- **`EnvironmentSurfaceComponent.map`** est un `DirectionalMapGenerator` : par défaut un `CubeMapFileDirectionalMapGenerator`
  (vide) ; sous-classes trouvées : `EquirectangularDirectionalMapGenerator` (`generator` = un `TextureGenerator`, l'image
  panoramique ; `orientation`, `mirror`, `cylindricalDistort`, `topSmoothing`, `bottomSmoothing`), `SkyDirectionalMapGenerator`,
  `UniformDirectionalMapGenerator`, `SphereDirectionalMapGenerator`. `reflectance` : `PureReflectionReflectanceModel` par
  défaut, `FresnelReflectanceModel`, `SimpleReflectanceModel`.
- **Le Show (master Scene) accepte un `MaterialBank` dans ses `tools`**, à côté des `SharedElement` : un matériau de banque
  qui y est mis est référençable par n'importe quel `GeometryLayer` du projet (`ReferenceGeometryLayerUser`, `location` 1 +
  `directPointer`, voir plus haut). `bank.materials` accepte aussi un `PBRSurfaceGeometryRenderer`. Retirer le matériau de la
  banque laisse les références à `target.get() = None` (calque invisible) : les recréer ou les re-pointer.
- **Une Compo mise dans un `SharedElement(TextureGenerator)`** (contenu cloné dans les `tools` du Show) n'a plus de parent
  dont hériter la résolution : avec `rasterizer.resolution.preset` = 41 (héritée) SMODE marque le calque « Empty resolution »
  (croix rouge). Donner au clone une résolution explicite (preset 40, `linked` False, `width`/`height` copiés de l'original)
  avant de l'ajouter.
- **Remplacer le code d'un Script en place** : `tool.script.sourceCode.set(texte)` sur le `PythonScriptTool` (le
  `PythonScript` est dans `tool.script`, pas directement sur l'outil) ; en mode « At Every Update » le nouveau code tourne au
  frame suivant, les globals du module sont perdus sauf ce que le script garde lui-même.

## Caméra de la Compo (R15)

- `compo.currentCamera.get()` (caméra courante, celle de la liste des éléments) peut être **différente** de
  `compo.defaultCamera` (caméra interne d'une Compo neuve). Lire d'abord `currentCamera`.
- Placement `TargetOrientationDistance3dPlacement` (caméra « orbitale ») : `target` (`Position3d`),
  `orientation` (`EulerAngles`, ordre 0), `distance` ; **pas de `position`** (AttributeError). Frustum
  `FieldOfViewPerspectiveFrustum` : `horizontal` / `vertical` en radians.
- Rotation monde de la caméra = `Rz·Ry·Rx(orientation)` (sans transposée), position = `target + R·(0,0,distance)`.
  Vérifié en projetant des points connus (perspective, FOV 60°) et en comparant aux pixels d'une capture :
  4,7 px RMS contre 36 px pour la convention suivante. Un plan billboard = `R_cam · Rx(-90°)`.

## Texte (TextLayer)

- `TextLayer` = `generator` `LocalTextGenerator` (`text` MultiLineString `.set('...')`, accents OK ;
  `style.size`, `style.foreground` `HsvColor` en 0-1, **`style.background` = `Option(HsvColor)` : `.enabled` +
  `.value` (alpha = opacité du fond)**) + `renderer` `DefaultTextRenderer` : `placement.position` (fractions
  0-1 de la compo), `size.width.type` (0 auto, **1 wordWrap**, 2 shrinkToFit) + `size.width.size` (px),
  `size.height.type` (0 auto), `style.alignment` (0 middleCenter, 1 middleLeft, 2 middleRight, 3 topCenter,
  4 topLeft). Résolution de la compo : `compo.rasterizer.resolution.width.get()`.
- Pour qu'un texte d'avertissement ne soit pas rendu : `layer.activation.set(False)` et texte vide quand
  il n'y a rien à dire.
- **Ancre, police, opacité (R15, 31/10/2026)** : `renderer.placement.position` désigne le point d'**ancre**, par défaut
  le **centre** de la boîte de texte (un texte aligné à gauche à `position.x = 0.1` sort de l'écran). Pour poser le coin
  haut-gauche : `placement.anchor.x = 0.0`, `placement.anchor.y = 0.0`. Police : `generator.font` est un `FontSelector`
  (`type` = `selectName`) dont `font` (`FreeTypeFontName`) se règle par `generator.font.font.set("Consolas")` (le défaut
  est `Arial`, proportionnelle : un log en colonnes ne s'aligne pas). `renderer.opacity.set(0.0..1.0)` existe sur le
  texte et sur le `SingleTextureRenderer` d'un `TextureLayer`.
- **Plantage d'introspection (R15, 31/10/2026)** : un `dir()` / `getOilClassName()` enchaînés sur `generator.font`,
  `renderer.placement` et `renderer.atlas` d'un `TextLayer` jetable, dans un seul appel, a fait **planter Smode**.
  Les mêmes attributs lus **un par appel** passent sans problème.
- **Pas de classe de bloom/glow** (`BloomTextureModifier`, `GlowTextureModifier`... n'existent pas) et
  `BlurV8TextureModifier` n'a pas de `blendingMode` : pour une lueur, afficher le contenu deux fois (sous-compo) dont
  une copie floue en `linearDodge`.

## Parameter banks liées à un Script (R15)

- Un `Parameter(Boolean)` / `Parameter(Angle)` / ... (`Oil.createObject('Parameter(Angle)')`) porte
  `label`, `value`, `expose`, `modifiers` et **`targets` : `OwnedVector(LinkTarget)`** — pas besoin de
  `LinkBank` : `lt = Oil.createObject('ParameterLinkTarget'); lt.target.set(script.maVariable);
  p.targets.append(lt); bank.parameters.append(p)`. Valeur initiale du Parameter = valeur courante de la
  variable. Le Parameter prend la couleur de son bank (`colorLabel`). Voir aussi la section « Scripts qui
  s'auto-installent » : le Parameter lié repose sa propre valeur sur le script.
- **Banc d'essai hors du projet (vérifié R15, 22/11/2026)** : une `Compo` faite par `Oil.createObject("Compo")` et jamais insérée
  accepte `tools.append(ParameterBank)` ; ses `Parameter(Percentage)` / `Parameter(Boolean)` se règlent (`value.set`) et ses
  `Parameter(Trigger)` se déclenchent (`value.trig()`), `removeAt` et `label.set` marchent aussi. Pratique pour tester le code
  d'un Script qui construit une banque (en lui donnant un faux `tool` dont `parentElement` est cette Compo) sans rien
  ajouter au projet ouvert. `Percentage` : `set(0.58)`, `toString()` relit `58.000`.
  **Les liens n'y tournent pas** : dans une telle Compo, un `Parameter` lié (`ParameterLinkTarget`, avec ou sans
  modificateurs de lien) à un autre Parameter de la même banque ne lui passe pas sa valeur, même plusieurs appels plus
  tard (cible restée à 0). Tester un lien dans le projet (il ne se retire ensuite que par un Script ou à la main, jamais
  par le pont).
- **`ParameterLinkTarget` (vérifié R15, 22/11/2026)** : variables `label` (String, réglable), `activation`, `modifiers`
  (`OwnedVector(LinkModifier)` : les modificateurs de lien par cible existent bien), `target` (`ObjectWeakPointer`),
  `forceTargetChangedNotificationWhenEquals`. Modificateurs de lien qui existent (`Oil.createObject` marche) :
  `ToggleLinkModifier` (aucun réglage : bascule un Boolean), `InverseLinkModifier` (aucun réglage), `ModuloLinkModifier`
  (`divisor`), `RemapLinkModifier` (`inputRange`, `outputRange`, `inverse`), `ClampLinkModifier` (`min`, `max`),
  `MultiplyLinkModifier`, `OffsetLinkModifier`, `SetConstantLinkModifier`, `SmoothLinkModifier` ; `FunctionLinkModifier` est
  abstrait (donner ses types entre crochets). Noms inconnus : `Threshold`, `Step`, `Round`, `Quantize`, `Trigger`, `Counter`,
  `Not`, `Gate`, `Pulse` + `LinkModifier`. Un `Interval(Real)` (les plages du Remap) a `center`, `size`, `begin`, `end`,
  `invertible`.
- **Réglages d'un autre Script (vérifié R15, 22/11/2026)** : ses variables déclarées (`nom: Oil.Type(v)`) sont dans
  `tool.dynamicVariables` et en attributs (`tool.bandMap`) ; elles n'ont pas de `getName()`, seulement
  `getFriendlyName()` (camelCase coupé : `bandMap` -> `Band Map`, `audioFlash` -> `Audio Flash` ; un chiffre seul après une
  lettre minuscule est détaché : `v1` -> `V 1`, mais `audioV1` -> `Audio V1` : comparer sans espaces). La même variable revient
  toujours comme le même objet Python (`tool.dynamicVariables[0] is tool.port`, `tool.port is tool.port`) : `is` suffit pour
  retrouver la cible d'un `ParameterLinkTarget` (`lt.target.get() is var`). Un Script posé dans une Compo jamais insérée
  ne s'exécute pas, même par `execute.trig()` : aucune `dynamicVariables` (0, `numExecutions` 0). `getUniqueIdentifier()`
  d'une variable lève `TypeError` (juce::Uuid non convertible).
- Échelle d'un calque 2D : `layer.renderer.placement.scale.scaleFactor` est un `Size2d(UnboundedPercentage)` lié
  (`linked` True) : `width.set(0.5)` met largeur et hauteur à 50 %. Un appel du pont qui attend (`time.sleep`) bloque les
  images de SMODE : lire une valeur qui bouge en deux appels séparés.
- Le `colorLabel` de tout élément : `c = o.colorLabel; c.red.set(r/255)` (valeurs 0-1, `SrgbColor`). Piège : le `toString()`
  d'une composante se relit en pourcentage (`64.706` pour A5), mais `set()` prend 0-1 : recopier la valeur lue la sature à FF.
  `c.toString()` donne l'hexa (`FFA500`).

## Vérifier visuellement (hors API)

Le rendu ne se lit pas par script. Technique qui marche : PowerShell, `GetWindowRect` du processus
Smode + `Graphics.CopyFromScreen` sur ce rectangle seul (jamais l'écran entier), puis lecture du PNG.
Recadrer sur le viewport pour lire une icône ; la barre d'état en bas de la fenêtre donne les erreurs
de rendu (« No direct pointer », « Unspecified reference », « No Triangles... »).
Attention : si la fenêtre Smode est sur un autre écran avec d'autres fenêtres par-dessus, la capture les inclura.
**Sans prendre le focus (R15, 12/11/2026)** : `PrintWindow(hwnd, hdc, 2)` (`PW_RENDERFULLCONTENT`) depuis PowerShell capture la fenêtre Smode même cachée
derrière d'autres fenêtres, rendu compris (vérifié sur une fenêtre de sortie 1920 x 1080), environ 250 ms par capture plein cadre.

**Capturer l'image d'un générateur (R15, 19/11/2026)** : aucun objet atteignable depuis Python ne relit les pixels d'une
texture. `PngFreeImageFileExporter` (et les autres `...FreeImageFileExporter`) n'a que ses réglages (`compression`,
`exportAlpha`, `interlaced`) ; `TextureDownload` / `PixelToDmxDownload` existent dans les DLL mais ne sont pas des types Oil
(`unknown Oil type name`) ; l'export vidéo depuis Python est bloqué par la licence (voir *Export vidéo depuis un script*) ;
`MakeContentScreenshotsTask` (`inputFile`, `outputFile`, `numFrames`, `intervalBetweenFrames`) rend des PNG depuis un
**fichier** de contenu, hors ligne, pas depuis un élément vivant du projet.
- **Ne pas appeler l'API web de SMODE en live** : un élément `HttpServer` ajouté aux outils du projet (`httpConfiguration.runServer`,
  écoute par défaut sur 127.0.0.1:8080) puis des requêtes sur `/api/live/routes` et `/api/live/screenshot` ont figé SMODE
  (« Ne répond pas ») environ 6 minutes, connexions restées en `CLOSE_WAIT`. Retirer l'élément ensuite.
- Ce qui marche : `PrintWindow(hwnd, hdc, 2)` sur la fenêtre de l'éditeur (classe JUCE, titre « Smode »), depuis un autre
  processus, rendu du viewer compris, même cachée derrière d'autres fenêtres (1 à 2 s avec le lancement de PowerShell). Le
  viewer n'est pas une fenêtre enfant (une seule HWND pour tout l'éditeur) et les coordonnées UIA ne sont pas fiables : la
  zone se choisit à la main (un cadre posé sur la capture figée, gardé en pixels de la fenêtre pour être repris). Les fenêtres
  de sortie sont des HWND séparées (classe `OpenGL`, titre « Window »). Découper la capture au cadre visible
  (`DwmGetWindowAttribute` 9, `DWMWA_EXTENDED_FRAME_BOUNDS`) : une fenêtre agrandie déborde de 8 px.
- `colorLabel.toString()` d'un élément sans couleur d'étiquette vaut `000000`. `Oil.createObject(classe).getFriendlyName()`
  donne le nom affiché d'une classe de générateur (« Brick » pour `BrickTextureGenerator`).

## Scene imbriquée (nested Scene layer)

`Scene` est une classe Oil à part entière (confirmé `getOilClassName() == "Scene"`), pas juste le
nom informel de `masterScene`. Un layer de `masterScene.layers` (ou de `Scene.layers`, récursif)
peut être directement de classe `Scene` (pas seulement `TextureLayer`/`GeometryLayer`) — elle a
alors ses propres `layers[]`, `mainAnimation` (`OwnedPointer`, comme `Compo.mainAnimation`) et
`tools` (`OwnedVector(Tool)`, comme `compo.tools`). C'est exactement ce qu'affiche l'UI comme
"Scene" avec ses enfants "Main Timeline" / "Parameters" / "Animations" / "Links" / (calques).

Une `Scene` fraîchement créée (`Oil.createObject("Scene")`) a tout vide : `mainAnimation=None`,
`tools` et `layers` de taille 0 — rien n'est créé par défaut, tout est à construire à la main.

Les 3 banks visibles dans l'UI sous une Scene/Compo sont 3 classes Oil différentes, pas juste des
labels du même `ParameterBank` : `ParameterBank` ("Parameters"), `AnimationBank` ("Animations"),
`LinkBank` ("Links") — toutes ajoutées via `.tools.append(...)`. Leur `.label` reste une chaîne
vide même en usage normal (le nom affiché dans l'UI vient du type, pas de `.label`).

Pattern complet vérifié (règle d'or : tout configurer avant le dernier append) :
```python
scene = Oil.createObject("Scene")
scene.label = "Scene"

tc = Oil.createObject("TimelineCue")
scene.mainAnimation = tc                       # OwnedPointer, assignation directe comme Compo

scene.tools.append(Oil.createObject("ParameterBank"))
scene.tools.append(Oil.createObject("AnimationBank"))
scene.tools.append(Oil.createObject("LinkBank"))

compo = Oil.createObject("Compo")
compoLayer = Oil.createObject("TextureLayer")
compoLayer.generator = compo
compoLayer.label = "Compo"
scene.layers.append(compoLayer)

script.project.masterScene.layers.append(scene)   # dernier append
```
`label` (sur `Scene`/`TextureLayer`, wrappé en `_cppSmodeOil.String`) accepte l'assignation directe
`obj.label = "texte"` aussi bien que `.set()`/`.get()` — les deux fonctionnent, contrairement aux
enums qui exigent `.set()`.
(Script prêt à l'emploi : [smode-new-scene](https://github.com/gyomh/smode-new-scene).)

## Système de Parameters / Links / Cues

- `ParameterBank` (dans `compo.tools`) + `Parameter(Type)` (ex. `Parameter(Angle)`,
  `Parameter(SpeedFactor)`, `Parameter(Boolean)`) exposent des contrôles dans l'UI Smode.
- Lier un paramètre à une propriété cible : créer un `ParameterLinkTarget`, `.target.set(var)`,
  puis `sourceWithTargets.targets.append(lt)`.
  **Un Parameter construit par script ne pousse pas sa valeur de départ** : `p.value.set(0.584)`
  avant que le lien existe laisse la cible à sa propre valeur (mesuré : calque Trace resté à 0.5
  alors que le Parameter affiche 0.584, plusieurs images plus tard) ; la cible ne suit qu'à partir
  du premier changement de `p.value`. Écrire aussi la valeur de départ dans la cible (et dans
  chaque cible liée par un `ParameterLinkSource` sur ce Parameter).
  **Des liens lisibles par l'utilisateur** : un lien fait à la main dans l'UI SMODE sur un Parameter
  de banque est un `ParameterLinkTarget` dans `p.targets`, affiché sous le Parameter dans l'arbre et
  nommé automatiquement `<Élément> Position -> Y`. Un `Link` de `LinkBank` dont la source est un
  `ParameterLinkSource` sur `p.value` fonctionne mais l'UI le montre relié à rien : mettre toutes
  les cibles d'un Parameter dans `p.targets` (un mapping inverse va dans les `.modifiers` de cette
  cible), jamais dans une LinkBank à part.
  **Relier les cibles APRÈS l'insertion de la Compo dans la scène, sinon elles cassent en Shared Element** :
  un `lt.target.set(var)` fait quand l'objet de `var` n'est pas encore dans la scène fonctionne, mais la
  cible devient vide (`<Disconnected>`) dès que l'utilisateur convertit la Compo en élément partagé (UI).
  Mesuré sur la même Compo : cible reliée avant insertion perdue, cible reliée après insertion conservée
  (comme un lien fait à la main). Les pointeurs vers des objets déjà dans le projet (canal d'un appareil
  audio) tiennent. Tout construire, insérer la Compo, puis relier toutes les cibles. Un simple
  `compo.clone()` remet bien les cibles dans les deux cas.
- **`Interval(Frequency)` (ex. `AudioSpectrumLinkSource.extractor.frequencyInterval`) a `center` et `size`**
  (variables `Frequency`) en plus de `begin`/`end` : `center.set(x)` déplace les deux bornes en gardant la largeur
  (40-250 -> centre 1000 = 895-1105) ; `size.set(w)` garde le centre. Régler `begin` puis `end` un par un est
  limité par l'autre borne (begin 895 alors que end vaut encore 250 -> reste 250). `Frequency` s'arrête à 0 ; le
  begin de l'extracteur s'arrête à 22,05 Hz.
- **Décaler deux paramètres de la même quantité, visiblement** : un Parameter dont les `targets` pointent sur la
  `value` d'autres Parameters de banque, chaque cible avec un `OffsetLinkModifier` (`offset` = `Real`, plus
  `complement` = Trigger). Les Parameters pilotés affichent la nouvelle valeur ET la transmettent à leurs propres
  cibles (chaîne mesurée sur 2 images). Autres modificateurs de lien existants : `MultiplyLinkModifier` (`factor`),
  `ClampLinkModifier` (`min`, `max`), `RemapLinkModifier` ; `AddLinkModifier` / `ScaleLinkModifier` n'existent pas.
  Une valeur réglée dans le même appel que celui qui construit les liens n'est pas transmise : la régler une image plus tard.
- **Les curseurs de fréquence sont logarithmiques** : les mêmes Hz ajoutés à deux Parameters `Frequency` déplacent
  plus loin à l'écran celui du bas (+980 Hz = x1,73 sur 1335 Hz, x1,31 sur 3120 Hz). Pour déplacer une bande « pareil »
  sur les deux curseurs, la déplacer en octaves : un Parameter Center (centre géométrique racine(min x max)) avec des
  cibles `MultiplyLinkModifier` (min = c / k, max = c x k, k = racine(max / min)) ; le `frequencyInterval.center`
  (arithmétique) de l'extracteur reçoit c x (k + 1/k) / 2, en première cible. Testé avec des sauts 200 Hz <-> 8000 Hz
  dans les deux sens : rapport max / min conservé.
- `bank.parameters.insert(i, p)` place un nouveau Parameter à un rang donné de sa banque (`insert` d'OwnedVector fonctionne).
- Déplacer une forme sans toucher son calque : `TransformShapeModifier` dans `shapeGenerator.modifiers` (son `placement` =
  `Parametric2dPlacement` : `anchor`, `position`, `rotation`, `scale.scaleFactor`). Le `renderer.placement.position` du calque
  se lit AVANT lui : un script qui lit la position d'une forme pour en dessiner une autre reste aligné si les deux formes ont
  le même modificateur.
- `FunctionCue(Type)` (ex. `Angle`) + `ParametricScalarFunction({input=Seconds, output=Angle})`
  + une `shape` (`LinearRampFunctionShape`, `NoiseFunctionShape`...) pour des animations en boucle.
  **Toujours régler explicitement** `minimum`/`maximum`/`period`/`wrapMode`/`phase`/`offset`/
  `repetitions` — les défauts silencieux (souvent `maximum=minimum=0`) donnent une sortie plate
  sans aucune erreur.
- Pour des cibles avec des plages de sortie différentes depuis une seule source : ne pas relier
  directement (même valeur brute partout) — donner à chaque `ParameterLinkTarget.modifiers` son
  propre `FunctionLinkModifier({input=Percentage, output=Percentage})` avec une `KeyframeFunction`
  (2 `Keyframe` mini, interpolateurs par défaut = `StepKeyframeInterpolator` → forcer
  `LinearKeyframeInterpolator` explicitement sur `.inputInterpolator`/`.outputInterpolator`).
- **Mirorer un champ live vers un autre (ex. `TimelineCue.transport.position` → `Text` d'un
  `LocalTextGenerator`, pour un affichage timecode)** : la bonne méthode est **"Expose As..."**
  (clic-droit UI sur le champ source) puis glisser le résultat sur le champ cible — Smode crée
  un `Link` dans un `LinkBank` (dans `compo.tools`) avec `.source` = `ParameterLinkSource`
  (`.target` = WeakPointer vers le champ SOURCE, ex. `transport.position` ; `.modifiers` contient
  un `ToStringLinkModifier` qui fait la conversion `Seconds` → texte formaté timecode
  `H:MM:SS:FF`) et `.targets` = un `ParameterLinkTarget` (`.target` = WeakPointer vers le champ
  DESTINATION, ex. `textGenerator.text` ; `.modifiers` vide).
  **Reconstruire cette structure via script semblait ne pas fonctionner** au premier essai, même
  en reproduisant fidèlement la structure complète (`Oil.createObject("Link")` +
  `ParameterLinkSource`/`ParameterLinkTarget` + `ToStringLinkModifier` sur `.modifiers` de la
  source + `.target.set(prop)` sur les deux bouts + `linkBank.links.append()`) : le `Link` se
  crée sans erreur, structure identique en introspection (classes, cibles résolues, modifier
  présent) à un Link natif, mais restait figé sur sa valeur placeholder.
  **Cause racine trouvée : ce n'est pas le Link, c'est l'absence de `target` sur la Compo.** Une
  `Compo` embarquée via un `TextureLayer` (`compoLayer.generator = compo`) sans que
  `compoLayer.renderer.target` pointe vers une `ContentMap` (ou autre destination de rendu)
  n'est **jamais évaluée par le moteur** — ni son rendu, ni ses `Link`s, ni rien d'autre à
  l'intérieur, qu'ils soient natifs ou créés par script. Dès qu'un target est assigné
  (`compoLayer.renderer.target.set(contentMap)`, avec `contentMap` pris dans
  `script.project.pipeline.contentMaps`), un `Link` scripté identique à celui décrit ci-dessus se
  met à jour en continu **sans aucune action manuelle**, dès sa création — confirmé en lecture
  active (`text` suivant `transport.position` image par image). Toggler `link.activation` (essayé
  avant de trouver la vraie cause) ne donnait au mieux qu'une évaluation ponctuelle figée — piste
  abandonnée, inutile une fois le vrai problème (target manquant) identifié.
  **Règle générale, pas spécifique aux Links** : toute Compo construite par script et destinée à
  un comportement "live" (Links, Scripts internes, animations) doit recevoir un target dès sa
  construction, sinon rien ne s'anime dedans, même si tout est structurellement correct. Note :
  ceci n'annule pas la limite documentée plus haut sur `renderer.target.set()` qui ne réactive
  pas forcément l'AFFICHAGE d'une ContentMap déjà utilisée ailleurs (bug distinct) — ici on parle
  de l'évaluation/exécution du contenu de la Compo elle-même, qui elle fonctionne dès l'assignation
  du target, sans étape manuelle supplémentaire.
- **Couleur pilotée par un pourcentage à travers un dégradé de clés (fait à la main dans l'UI SMODE, relu par script, R15,
  23/11/2026)** : exposer une couleur dans un `ParameterBank` puis poser une fonction de type « Keyframes » sur son lien donne
  `Parameter(Percentage)` (label vide : l'arbre l'affiche « <Élément> Color ») → `targets[0]` = `ParameterLinkTarget`
  (`.target` = la variable `HsvColor`) → `modifiers[0]` = `FunctionLinkModifier(Percentage, HsvColor)` → `.function` =
  `KeyframeFunction(Percentage, HsvColor)` → `.keyframes` = des `Keyframe(Percentage, HsvColor)` (`position` 0..1, `key` = une
  `HsvColor` : `red`, `green`, `blue`, `hue`, `saturation`, `value`, `alpha`, toutes en `Percentage` ; `str(key)` = `"FF0000FF"`).
  Les clés posées dans l'UI sont en `LinearKeyframeInterpolator` (`linkInterpolators` True) et restent dans l'ordre où on les a
  posées (0, 1, 0,48), pas dans l'ordre des positions. **Par script, la même chaîne se construit** (vérifié sur une Compo hors
  projet) : `Oil.createObject("FunctionLinkModifier(Percentage, HsvColor)")`, `m.function =
  Oil.createObject("KeyframeFunction(Percentage, HsvColor)")`, des `Keyframe(Percentage, HsvColor)` ajoutées dans l'ordre des
  positions, `linkInterpolators` False et les deux interpolateurs posés (`LinearKeyframeInterpolator`, ou
  `StepKeyframeInterpolator` pour des paliers) ; le `ParameterLinkTarget` reçoit son modificateur avant `target.set(...)`. Le
  Parameter ne poussant pas sa valeur de départ (voir plus haut), écrire aussi la couleur de départ dans la cible. Une
  `FunctionCue(Percentage)` (+ `ParametricScalarFunction(Seconds, Percentage)`) sur `p.value` anime la position.
  Où trouver une `HsvColor` : `UniformTextureGenerator.color` (Solid), `Compo.background`, `ShapeLayer.renderer.fill.color` /
  `.stroke.color`, `PointLight.diffuse.color`, et la couleur unie d'un rendu 3D : `map.color` de `components[0]` pour
  `SurfaceGeometryRenderer`, `map.color` du rendu lui-même pour `ThickLinesGeometryRenderer`, `TubeLinesGeometryRenderer`,
  `SimplePointsGeometryRenderer`, `BallPointsGeometryRenderer` (leur `map` est un `UniformTextureGenerator` à la création).
- **Un dégradé pour plusieurs couleurs (R15, 01/12/2026)** : un même `Parameter(Percentage)` peut porter plusieurs
  `ParameterLinkTarget`, chacun sur sa `HsvColor` avec son `FunctionLinkModifier` et sa `KeyframeFunction` (utilisé avec 2
  et avec 28 couleurs) : bouger ou animer le Parameter les change toutes. Ne relier que la première variable d'un réglage
  laisse les autres immobiles.

## Timeline (TimelineCue)

- `Compo.mainAnimation` (`MainAnimationOwnedPointer`) accepte un `Oil.createObject("TimelineCue")`
  — assignation directe (`compo.mainAnimation = tc`), pas `.set()` (règle OwnedPointer habituelle).
- `TimelineCue.createBlock(element)` → `(ElementTrack, ElementTrackBlock)` : crée le track ET le
  bloc pour un layer donné en une seule fois, positionné au curseur. Repositionner ensuite à la
  main : `block.autoLength.set(False)` puis `block.position.set(secondes)` / `block.length.set(
  secondes)` (les deux en `Seconds`, pas en frames — convertir via le frame rate, voir plus bas).
- Structure sous-jacente (visible en clair dans un `.compo`/`.project` sauvegardé) :
  `TimelineCue.elementTracks` = `Map({key = WeakPointer(Element), value = ElementTrack})`,
  `ElementTrack.blocks` = `OwnedVector(ElementTrackBlock)`.
- Parcourir les clips : `for element, track in timeline.elementTracks.items()` ; `element.get()` donne
  le layer, `track.blocks[0]` le premier bloc (`.position` / `.length` en secondes). `elt.isChildOf(layer)`
  est **vrai aussi pour le layer lui-même** (`elt == layer` marche aussi). Pour une Scene, le propriétaire
  de la timeline est le layer (`scene.layers` + `scene.mainAnimation`) ; pour un layer Compo, c'est
  `layer.generator`. Toute timeline créée s'appelle « Main Timeline » (non renommable).
- **Bug d'affichage lié à l'ordre de construction** → voir "Bugs UI connus" : construire toute la
  timeline (`createBlock` + réglages) AVANT que la `Compo` soit insérée dans l'arbre du document
  fait planter la synchro du panneau Timeline (layers invisibles, lecture correcte quand même).
  Toujours insérer la `Compo` dans la scène d'abord, construire le `TimelineCue` ensuite.
- Frame rate global du projet, pour convertir images → secondes : `engine.configuration.timing.
  requestedFrameRate` (`VideoTimeBase` avec `.p`/`.q`, ex. 60/1 = 60fps). Pas de propriété
  framerate sur `Compo`/`Pipeline` — c'est un réglage moteur, partagé entre projets ouverts.
- **Animation de paramètres (R15)** : animer une position par clés crée dans la timeline principale
  (`project.masterScene.mainAnimation`, pas `compo.mainAnimation`) une entrée de
  `TimelineCue.parameterTracks` = `Map(ObjectWeakPointer → ParameterTrack(Seconds, Meters))` ; la piste a
  `targetParameter` et `function` = `KeyframeFunction` (`.keyframes`, `len()`, temps dans `.input`). Une piste
  par axe (`x`, `y`) de chaque `Placement`. Lecture par script : `ma.transport.position.set(t)`,
  `ma.transport.play.trig()` / `pause.trig()`, `ma.transport.playing.get()`.
- **Deux écrivains sur une même valeur** : la timeline **réécrit à chaque image** les paramètres qu'elle
  anime, y compris la valeur tenue après la dernière clé. Un Script « At Every Update » qui écrit aussi
  ces paramètres entre en conflit ; s'il compare « position lue » et « position que j'ai écrite » pour
  détecter une manipulation à la main, il prend la réécriture de la timeline pour un tirage (symptôme :
  animation qui saute 1 image sur 2 après la dernière clé). Remède : ne conclure à une action manuelle que
  si la valeur lue change **aussi par rapport à l'image précédente** (la timeline réécrit à l'identique, un
  tirage change à chaque image), ou ne pas écrire sur les paramètres animés.
- Diagnostic image par image : faire écrire une ligne par exécution du Script dans un fichier
  (`open(path, 'a')`), jouer la timeline par script, puis analyser le fichier (les appels du pont ne sont
  pas synchrones avec les images).
- **Timeline principale du projet = `masterScene.mainAnimation`** (peut valoir `None` tant qu'aucune n'est
  créée ; `masterScene.mainAnimation = Oil.createObject("TimelineCue")`). Glisser la timeline d'une Scene dedans
  dans l'UI crée une entrée `elementTracks` dont la clé est la **Scene** (R15, 11/10/2026) : `ElementTrack.target`
  = `ElementAutomationTarget` (`element`, `activation`, `intensity` = l'`opacity` de la Scene, `transport` = le
  transport de la timeline de la Scene), un `ElementTrackBlock` avec `autoLength = true` (longueur = celle de la
  timeline de la Scene). Même résultat par script : `tc.createBlock(scene)[1]`, puis `block.position.set(0)`
  (le bloc est créé au curseur) et `block.autoLength.set(True)`.
- `tc.transport.length.set(secondes)` suffit à redimensionner une timeline : `parameters.targetLength` et
  `timeCode.endTime` suivent seuls. Le **End** d'un export vidéo du projet (File > Export Video) est initialisé
  avec la longueur de la timeline principale.
- Retirer une piste : impossible par clé (voir `Map` plus haut) ; `tc.elementTracks.clear()` puis recréer les
  pistes voulues, ou couper une piste avec `track.activation.set(False)`. Après `clear()`, les wrappers Python
  des anciennes pistes/blocs pointent sur des objets détruits : ne plus jamais y toucher (crash n°6).
- **Les pistes faites par `createBlock` sont fragiles (R15, 20/10/2026)** : elles marchent, s'affichent dans le
  panneau Timeline et sont jouées, mais dès qu'une piste est ajoutée **depuis l'interface** (un élément lâché sur
  cette timeline), toutes les pistes créées par script sont effacées (`elementTracks` ne garde que la nouvelle ;
  les pistes de paramètres ne bougent pas). Les pistes issues d'un clone (Scene clonée) résistent. Correction
  testée : une fois les blocs posés, remplacer la timeline par son propre clone —
  `scene.getVariableByName("mainAnimation").set(scene.mainAnimation.clone())`. Pistes, blocs, fondus, pistes de
  paramètres et clés sont tous conservés (mêmes nombres, tous les pointeurs faibles résolus) et les pistes
  résistent ensuite à un lâcher.
- **Clés par script** : `tc.createKeyframe(paramètre, secondes, False)` → `(ParameterTrack, Keyframe)` pose une clé
  sur la valeur **actuelle** du paramètre (la régler avant) et crée la piste au besoin. Une clé neuve a
  `StepKeyframeInterpolator` des deux côtés : régler `kf.inputInterpolator` / `kf.outputInterpolator` via
  `kf.getVariableByName(...).set(Oil.createObject("LinearKeyframeInterpolator"))` (aussi `Ease...`, `Smooth...`,
  `Step...` ; `kf.linkInterpolators` = même interpolateur des deux côtés). Un segment utilise l'interpolateur de
  **sortie** de sa clé de gauche et celui d'**entrée** de sa clé de droite (Ease en sortie = départ lent, Ease en
  entrée = arrivée lente). `EaseKeyframeInterpolator` a une seule variable, `function` (un `ClassObject`, par défaut
  `SineFunctionShape` ; `QuadFunctionShape` existe) **sans setter depuis Python**. Reposer une clé au même temps
  AJOUTE une deuxième clé ; retirer avec `track.function.keyframes.removeAt(i)` / `.clear()`. `kf.position` est
  gardé exactement (pas arrondi à l'image).
- La timeline ne pilote ses paramètres **que pendant la lecture ou quand on déplace la tête dans l'UI** :
  `transport.position.set(t)` depuis Python sur une cue en pause ne réévalue pas les clés (les paramètres gardent
  la dernière valeur écrite par le script) ; relire un paramètre ensuite ne vérifie donc pas l'animation.
- **Fondus de bloc** : `block.footage.intensity.fadeIn` / `.fadeOut` sont des `Option(OpacityEaseParameters)` :
  `.enabled.set(True)`, `.value.length.set(secondes)`, `.value.getVariableByName("shape").set(
  Oil.createObject("LinearRampFunctionShape" | "SineFunctionShape"))`.
- Les timecodes d'un bloc vidéo (`footage.position.in` / `out`, `targetLength`) sont écrits à la cadence **du
  média** : `0:00:02:28` sur un clip à 30 i/s = 2 s + 28/30, pas 28/60 sur un projet à 60 i/s.
- **Bloc vidéo créé par `createBlock`** (R15, 30/10/2026) : `block.footage.position.automateTransport` vaut `False`, la
  vidéo reste donc figée sur sa première image quand la tête de lecture avance (« Automate Transport » dans
  Footage - Position du bloc) ; le passer à `True` et la vidéo suit la tête de lecture depuis le début du bloc. La
  longueur du bloc relue est celle du média, pas celle écrite avec `length.set()` (constaté après le clonage de la
  timeline).
- **Activation d'un Element ou d'une piste** : `obj.activation.set(False)` / `.set(True)`. La valeur est lue comme un
  **booléen** : `set(2)` (la valeur « inactive ») ou `set(3)` l'ALLUME. En lecture, `ActivationState` vaut 0 = active,
  1 = activationRequested (sera actif avec son parent, ex. calques d'une scène inactive), 2 = inactive. Un calque
  éteint ainsi reste éteint quand sa compo parente est activée par un bloc ; une piste de paramètre dont les clés ont
  été effacées s'éteint de la même façon. **Piège (22/12/2026)** : lire `activation.get() != 0` comme « éteint » prend tout
  calque d'une scène inactive (valeur 1) pour un élément dont l'œil est lui-même éteint ; seule la valeur 2 est l'œil de
  l'élément éteint. Un éditeur qui copiait cette lecture regrisait sans cesse un node qu'il venait d'allumer.
- **Chargement d'un Element** (le Load / Unload des menus de SMODE) : `obj.loading`, un `ActivationState` comme `activation`,
  `set(False)` décharge (0 → 2 en lecture), `set(True)` recharge. L'œil seul garde l'élément sur le GPU et son Script en marche :
  pour libérer un outil ou un Script de plugin, fermer l'œil ET décharger ; pour le rallumer, charger d'abord, puis ouvrir l'œil.
  Vérifié sur un `PythonScriptTool` de `project.tools` (16/11/2026). `del tools[i]` est refusé sur un vecteur Oil : `tools.removeAt(i)`.
- `scene.clone()` (tout sous-arbre d'Element) donne de nouveaux UUID et remappe les pointeurs faibles de la
  timeline vers les copies : dans le clone détaché `WeakPointer.get()` renvoie `None`, une fois inséré ils
  pointent vers les éléments du clone (blocs, fondus et clés suivent).
- Une Scene faite par `Oil.createObject("Scene")` n'a **pas** de `mainAnimation` (`None`) : lui donner une
  `TimelineCue` avant de l'insérer.

## Modificateurs, générateurs et masques (aperçu)

Constats d'usage (R13-R15), classes vues en construisant des scripts :
- **Effets de post-traitement d'une Compo** (`PixelateTextureModifier`, `FeedbackTextureModifier`...) :
  s'ajoutent à `compo.modifiers` (niveau Compo), pas à `renderer.effects`. Un calque frère placé hors de la Compo
  ne subit pas ces effets.
- **Masque d'un dégradé** : une Compo interne contenant une forme sert de `TextureLayerTextureMask.generator`
  sur un `MaskTextureModifier` appliqué à un `GradientTextureGenerator` ; dégradé multicolore via
  `QuadritoneColorFunction` (4 couleurs + 2 positions intermédiaires).
- **Forme point par point** : `PathShapeGenerator.path.points`, chaque `Path2dControlPoint` a
  `position.x/.y`. Trois points à la même X (bas fixe / oscillant / bas fixe) donnent des barres à transitions
  plates ; l'alternance fixe/oscillant donne des pics arrondis. Un point peut être la cible
  (`ParameterLinkTarget.target.set(cp.position.y)`) d'un Link audio.
- **Proportionnalité** : `ParameterLinkSource` + `MultiplyLinkModifier` (facteur par cible) relie un seul
  `Parameter` à N cibles à des échelles différentes (voir aussi `FunctionLinkModifier` plus haut).
- `TestPatternTextureGenerator` : chaque composant (`grid`, `horizontalBar`, `verticalBar`, `diagonals`,
  `corners`, `cornerCircles`, `centeredCircles`, `edges`, `logo`, `coloredCheckerBoard`, `resolutionText`,
  `tileLabels`, `labelText` ; `labelText` et `tileLabels` sont deux composants distincts) a son `.enabled`,
  tous actifs par défaut selon le preset : pour n'en montrer qu'un, désactiver explicitement tous les autres.
  Le générateur a aussi son propre `.background` (couleur avec alpha).
- `UpscaleTextureModifier` (natif) : `algorithm` 0 = SimpleUpscale, 1 = SuperRes (2 et plus invalides),
  `upscaleFactor`, `outputResolution`, `enhence` (netteté), `intensity`, `strong`, `withoutMaxine`. En
  SimpleUpscale ce n'est **pas** de l'IA (ni Maxine) : un simple agrandissement plus un peu de netteté, coût
  quasi nul en performance.
- `StreamDiffusionTextureModifier` (paquet SmodeTech StreamDiffusion-R15) : `mode` et `acceleration`
  (enum `StreamDiffusionAcceleration` : 0 = none, 1 = torchCompile, 2 = tensorRT) sont **verrouillés dans
  l'UI** dès que le process est connecté, mais restent modifiables par `.set()` via script et déclenchent un
  rechargement du pipeline (`isStreamRecreating = 1`). `modelName` accepte un identifiant Hugging Face absent
  des presets (ex. `IDKiro/sdxs-512-0.9`). Un process Python crashé ne se relance pas (`execute.trig()`,
  bascule d'`activation`, `resetEvent` : sans effet) : il faut supprimer et recréer le modificateur. Le
  retrouver par **nom** (recherche récursive) car son index bouge quand d'autres modificateurs sont ajoutés. Script prêt à l'emploi :
  [smode-streamdiff-ctrl](https://github.com/gyomh/smode-streamdiff-ctrl).

## Placement 2D des calques, masques et exposure (R15, 18-20/10/2026)

Mesuré en reconstruisant des clips pré-rendus à partir de leurs images sources (`TextureLayer` dans une `Compo`) :
- **Empilement** : `compo.layers[0]` est le calque du **bas** (dessiné en premier), le dernier est au-dessus.
- **Réordonner des calques image sans `removeAt`** (30/10/2026) : échanger leurs fichiers,
  `layer.generator.file.path.set("<nom du Media Directory>/<dossier>/<fichier>.png")` (même forme que
  `file.path.get()`) ; aucun objet n'est détruit. Les pistes de timeline appartiennent à l'objet calque, pas au
  fichier : réappliquer clés et blocs après un échange. Ajouter un calque à une compo : `new = layer.clone()`, le
  régler, `compo.layers.insert(i, new)` (aucun souci constaté, dans une scène non active).
- `Parametric2dPlacement.position` (`Canvas2dPosition`) : fractions de la compo, **y vers le bas** (0 = haut),
  l'ancre (centre par défaut) y est posée. `rotation` (`Angle`) se règle en **radians**
  (`rotation.set(10)` = 572,958°), **positif = sens horaire** à l'écran.
- `ScaleFactorPlacement2dScale` : **100 % = les pixels propres de la texture** (une image de 2224 px dans une compo
  de 3840 px en couvre 0,579). `scaleFactor` est `linked` par défaut : `linked.set(False)` avant de régler
  `width` et `height` séparément. Autre mode d'échelle : `placement.getVariableByName("scale").set(
  Oil.createObject("SizePlacement2dScale"))`, `size` (`Canvas2dSize`) en fractions de la compo.
- Un placement Parametric met à l'échelle PUIS tourne : une image tournée puis écrasée (un disque incliné) est
  impossible avec lui. `Perspective2dPlacement` place la texture par ses **4 coins** : `position` est un
  `Quadrilateral` avec `a`, `b`, `c`, `d` (haut-gauche, haut-droit, bas-droit, bas-gauche, fractions
  `Canvas2dPosition`) — tout placement affine ou en perspective. Le mettre avec
  `renderer.getVariableByName("placement").set(Oil.createObject("Perspective2dPlacement"))`. (Ou imbriquer :
  tourner dans une sous-compo carrée, écraser le calque de la sous-compo.)
- `placement.previousMatrix` (`Matrix4d`, vecteurs lignes, fractions de la compo) = la matrice de la dernière image
  rendue : taille et position réelles à l'écran, une fois le calque dessiné.
- `Compo.background` (`HsvColor`, `00000000` par défaut) : `background.alpha.set(1.0)` pour un fond noir opaque
  (comme une vidéo).
- `GroupTextureRenderer.renderers` : une texture dessinée plusieurs fois, chaque `SingleTextureRenderer` avec son
  placement, son mode de fusion et son opacité (chacun peut avoir son propre bloc de timeline).
- **Masque dans l'espace de l'image** : `MaskTextureModifier` dans `generator.modifiers` (générateur image ou
  Compo), `masks` = `OwnedVector(TextureMask)` : `ShapeTextureMask` (`shape` = `RectangleShapeGenerator` ou
  `CircleShapeGenerator`, chacun avec son `placement` en fractions de l'image, `feather`, `inverse`,
  `blendingMode`) ou `GradientTextureMask`. Le construire complet avant de l'ajouter ; son placement peut recevoir
  des clés (une fenêtre qui suit une image qui bouge).
- `ExposureTextureModifier` (`exposure` en diaphs, `offset`, `gamma`, `intensity`) dans `generator.modifiers` :
  des clés d'`exposure` -8 ↔ 0 le long d'un fondu de bloc donnent un fondu plus beau que l'opacité seule.
- Les PNG 16 bits se chargent sans problème dans `ImageFileTextureGenerator`.

## Look écran CRT : bloom, warp bombé, scanlines, vignette (R15, 31/10/2026)

Construit pour une animation de faux OS (voir le motif `os_anim_crt.py`), sur `compo.modifiers` / calques du dessus :
- **Le bloom est un style du flou**, pas une classe : `BlurV8TextureModifier` avec `style.blendingModeWithInput.set(12)`
  (linearDodge), `style.luminosityThreshold` (0.30), `style.outputLuminosity` (1.4 = 140 %), `radius` 16. Le flou n'a pas
  de `blendingMode` propre ; `style` (`BlurStyleParameters`) contient aussi `aggregator`, `invertBlendingOrder`,
  `maskInterpretation`.
- **Depth of Field (R15, 22/11/2026)** : celui des menus de SMODE est `DepthOfFieldV8TextureModifier` (l'ancien
  `DepthOfFieldTextureModifier` est rangé dans les presets « Legacy »). Mêmes `quality` / `style` que le flou, plus
  `visualizeLayers`, `depthMap` (`WeakPointer(TextureGenerator)`) et **`cocFunction`** (`LensCocFunction`, le « Coc Function ·
  Lens DoF » du panneau) : `focusDistance` (`Option(PositiveMeters)` : `.enabled` False par défaut, `.value` 5 m ; désactivée,
  le panneau montre une distance calculée), `clippingDistances` (`ClippingDistanceInterval` : `begin` 0,1, `end` 100,
  `automatic` True, plus `center` / `size` / `invertible`), `focalLength` (mm, 20), `fNumber` (2), `aperture` (mm, 10),
  `imageDistance` (mm), `sensorDensity` (px/mm, 100), `maximum` (px, 20), `coeff`. Un chemin comme
  `m.cocFunction.focalLength.set(35.0)` marche.
- `style.aggregator` est un **objet possédé dont la classe est le choix** (`OwnedPointer(ColorAggregator)`) :
  `AverageColorAggregator` (par défaut), `MaximumColorAggregator`, `MinimumColorAggregator` ; on le change en affectant un
  nouvel objet (`m.style.aggregator = Oil.createObject("MaximumColorAggregator")`).
- `quality.downSampling` est un `Option(DownSamplingFactors)` : `.enabled`, `.value.width` / `.value.height`
  (`DownSamplingFactor`, un index : 0 `one`, 1 `oneOverTwo`, 2 `oneOverFour`... 6 `oneOverSixtyFour` ; le panneau affiche
  1 pour `one`) et `.value.link`. `quality.budget.lookups` est le Budget du panneau ; `perfectBudget` le « (Perfect: n) » à côté.
- **Distorsion barillet / coussinet = `WarpTextureModifier`** (warp de maillage, `points` = `OwnedVector(Warp2dPoint)`,
  chacun avec `position` et `delta`, deux `Canvas2dPosition` en fractions de la compo ; `precision.x/.y` = subdivisions,
  `editSource`, `perspectiveMapping`, `filtering`). Un Warp neuf démarre avec les 4 points de coin. **Faire `points.clear()`
  d'abord puis ajouter la grille LIGNE PAR LIGNE** (laisser les 4 coins par défaut en tête du vecteur déchire le maillage).
  9x9 points avec `delta = (0.5*u*K*r2, 0.5*v*K*r2)`, `u,v` dans [-1, 1], `r2 = u*u + v*v` : **K < 0 = barillet** (bords
  comprimés, coins noirs), K > 0 = coussinet ; K = -0.05 donne un look CRT. Mettre `editSource.set(False)` ; après
  `modifiers.append(w)`, un basculement `w.activation.set(False)` puis `set(True)` a été nécessaire pour qu'il s'affiche.
  Le placer EN DERNIER pour qu'il courbe aussi le bloom et les surcouches.
- **Scanlines** : `CheckerBoardTextureGenerator` avec `size.linked = False`, `size.width = 4000` (une seule colonne),
  `size.height = 3`, `evenColor` alpha 0, `oddColor` noir alpha 0.35, sur un `TextureLayer` en haut de pile.
- **Vignette** : `GradientTextureGenerator` (`type` `Circular2dGradient`, `gradient` `BitoneColorFunction`) : `beginColor`
  alpha 0 -> `endColor` noir alpha 0.95 ; le cercle est `position` (`Ellipse` : `center`, `size` en **pixels**, `rotation`),
  2600 x 1600 sur une compo 1920 x 1080 (`size.linked = False` d'abord). `renderer.blendingMode` d'un `TextureLayer` : il se
  règle par son index, voir « Modes de fusion » plus bas (17/11/2026 ; une note précédente le disait non pilotable).
- **`clear()` sur une scène construite plante Smode** (31/10/2026, deux fois) : `comp.layers.clear()` +
  `comp.modifiers.clear()` sur un Compo de 100+ calques avec un Warp. Reconstruire depuis un Compo vide. **Vider un document Compo autonome (pas de Scènes à retirer) marche avec `removeAt`, un élément à la fois** (R15, 31/10/2026, 13 calques imbriqués + Warp + Bloom + un script, sans plantage) : `tools.removeAt(i)` pour le script, `modifiers.removeAt(0)` deux fois, puis `layers.removeAt(names.index(nom))` de haut en bas ; les pistes de timeline des calques retirés disparaissent d'elles-mêmes (0 restante). **Un script qui met des calques en cache dans `globals()` doit indexer son cache sur l'objet script lui-même** (`c_ is script`), pas sur le Compo : après avoir vidé et reconstruit dans le même document, le Compo est le même objet Python, donc le cache gardait 148 calques périmés (détruits).

## Animation « timeline d'abord » : sous-Compos comme « fenêtres » animables (R15, 31/10/2026)

Construit pour une animation de faux OS de 30 s où chaque mouvement doit être une clé éditable (aucun mouvement piloté par script) :
- **`GroupLayer` n'a pas d'opacité** (seulement `placement`, `layers`, `tools`, `worldMatrix`). Pour fondre/déplacer/mettre
  à l'échelle un ensemble de calques avec des clés, les mettre dans un `Compo` fils (`rasterizer.resolution` perso
  1920x1080, `preset.set(40)`) affiché par un `TextureLayer` (`generator = subCompo`) : `renderer.opacity`,
  `renderer.placement.position/anchor`, `scale.scaleFactor.width/height` sont tous clés possibles. Des sous-Compos imbriqués
  dans un **document** Compo s'affichent sans cible. Fenêtre = un wrapper par fenêtre ; échelle autour du centre en mettant
  `anchor` = `position` = centre (fractions de la texture = de la compo) et `scale.scaleFactor.linked = False`, puis clés sur
  la largeur puis la hauteur (« la ligne s'ouvre, puis la fenêtre »).
- **Clés par `tc.createKeyframe(param, secondes, False)`** sur des paramètres de calques imbriqués dans des sous-Compos
  (`tc` = `mainAnimation` du document), sur `TextureLayer.renderer.opacity`, `placement.position.x/.y`,
  `scale.scaleFactor.width/.height`, `scale.size.width` d'un calque plein, et sur les **paramètres déclarés d'un
  PythonScriptTool** (`tool.dynamicVariables[i]`, ordre de déclaration, `Oil.Percentage`). 586 clés / 35 pistes en un appel.
  Les interpolateurs `Step` (défaut) font tremblement/clignotement ; `Linear`/`Ease` via `kf.linkInterpolators.set(False)` +
  `getVariableByName("inputInterpolator"/"outputInterpolator").set(Oil.createObject("EaseKeyframeInterpolator"))`.
  Une piste en `Step` garde la valeur de sa PREMIÈRE clé avant elle : ajouter une clé à t = 0 avec la valeur de repos.
- **Le texte ne se clé pas** (chaînes). Motif : le script déclare des paramètres `Progress` (0..1) clés sur la timeline
  (deux clés par ligne tapée : début et fin, valeur = caractères tapés / total) ; le script ne fait que
  `texte[:int(progress * len(texte))]`. Vitesse et pauses de frappe se règlent alors en clés. Garder le mouvement
  d'ambiance (barres, jauges, horloge) dans le script seulement s'il n'a pas à être recalé par l'utilisateur.
- Les clés ne sont évaluées **que pendant la lecture** (ou en déplaçant la tête de lecture dans l'UI) : pour vérifier une
  image depuis le pont, `transport.position.set(t - 0.25)`, `play.trig()`, attendre ~250 ms, capturer l'écran, `pause.trig()`
  (position réelle relue ; +-0,4 s). Appliquer le correctif du clone (`mainAnimation.set(mainAnimation.clone())`) dans un appel ultérieur.
- **Blocs de compo sur la timeline = règle d'organisation** (31/10/2026) : donner à chaque objet de premier niveau son propre bloc (`tc.createBlock(calque)` -> `(piste, bloc)` ; `block.autoLength.set(False)`, `block.position.set(s)`, `block.length.set(s)`) couvrant seulement la période où il sert : le calque n'est affiché que dans son bloc, et la timeline se lit comme une arborescence de fichiers (13 pistes pour la compo de faux OS). Sauter les calques qui ont déjà une piste (`for k, tr in tc.elementTracks.items(): k.get()`), l'utilisateur ayant pu placer des blocs à la main ; puis appliquer le correctif du clone dans un appel ultérieur (les 13 pistes d'éléments et les 35 pistes de paramètres ont survécu). **Tout élément animé a son bloc, imbriqués compris** : `tc.createBlock(calque)` accepte un calque profond dans des sous-Compos (ex. `Boot Logo/Progress Bar/Bar Fill`, `Desktop/Icon Network/Highlight`, `Window Terminal/Content`) ; 20 pistes d'éléments dans la compo de faux OS, le bloc couvrant les clés de l'élément. Plusieurs calques imbriqués peuvent partager un nom (3 `Highlight`) : identifier les pistes par l'objet calque, pas par le nom.
- Les paramètres d'un script se lisent par `getattr(script, nom)` (renvoie un `Percentage`, `.get()`).

## Organisation du projet : « dossiers » dans l'arbre et dans la timeline (R15, 31/10/2026)

Convention appliquée à la compo de faux OS (et règle à suivre pour tout projet Smode construit par script). Une sous-`Compo` affichée
par un `TextureLayer` est le « dossier » de l'arbre Elements ; un calque feuille est un « fichier ». `layer.label` et le `label` de la
sous-Compo portent le même nom lisible en title case (`Icon Network`, jamais `IC1_G3`).
- **Un objet = un dossier** : une icône, une jauge, une barre de progression, un cadre de fenêtre ont chacun leur sous-Compo, qui ne
  contient que leurs propres feuilles aux noms génériques lisibles (`Border`, `Background`, `Highlight`, `Glyph 1..n`, `Label`, `Track`, `Fill`...).
- **Arbre de la compo de faux OS** (13 entrées de premier niveau) :
  ```
  Boot Log                         Window Terminal / Window Network / Window System
  Boot Logo                          |- Frame    (Border, Background, Title Bar)
    `- Progress Bar (Border,          `- Content  (Title Text + Terminal Text | Traffic Label, Traffic Bars [Bar 1..24,
       Background, Fill)                          Baseline], Hosts Text | Gauge CPU/Memory/Link [Track, Fill, Gauge Name],
  Desktop                                        Info Text)
    |- Grid (Vertical/Horizontal Line n)
    |- Scan Line
    |- Top Bar (Background, Line, Left Text, Clock)
    `- Icon Terminal / Network / System / Archive (Border, Background, Highlight, Glyph n, Label)
  Cursor (Crosshair Horizontal/Vertical, Cursor Point) | Alert Denied / Granted (Band + texte) | Glitch Bars
  Fade To Black | CRT Scanlines | CRT Vignette
  ```
  Ordre = ordre du panneau Elements = ordre de dessin (le premier est dessous). Les modificateurs (`Bloom`, `CRT Curvature`) et le script
  sont à côté des calques.
- **La timeline reflète l'arbre** : un bloc par dossier de premier niveau, plus un bloc pour chaque élément imbriqué qui porte des clés
  (`Bar Fill`, les 3 `Highlight`, les 3 `Content`) : 20 pistes d'éléments, chaque bloc couvrant la période où l'élément sert (règle des
  blocs ci-dessus). `tc.elementTracks` est une `Map` à plat indexée par calque : l'imbrication n'y est PAS stockée, seulement dans l'arbre
  du Compo ; identifier une piste par son objet calque (`k.get()`) ou par le chemin complet `Window Terminal/Content`, jamais par le nom seul.
- **Recherche par chemin dans les scripts, pas par code** : enregistrer chaque calque sous son chemin complet et ses deux derniers noms
  (`"Icon Network/Glyph 1"`, `"Content/Terminal Text"`) en parcourant `compo.layers` -> `layer.generator.layers` pour les sous-Compos ;
  côté construction, un helper `at("Desktop/Icon Network/Highlight")` descend de la même façon.
- **Vérifié dans l'interface (31/10/2026) : le panneau Timeline montre l'arbre, repliable.** Les blocs imbriqués sont listés sous
  leur parent (`Desktop` > 3 `Highlight` ; `Window Network` > `Content`), un bloc se déplie sur les sous-éléments, et chaque paramètre
  clé (`Opacity`, `Position -> X/Y`, `Scale -> Scale Factor`...) est une ligne **sous l'élément qu'il anime**, ses clés en losanges dans
  la piste. Le survol d'une ligne donne le chemin complet (`Simulation OS Timeline -> Desktop -> Icon System -> Highlight`), ce qui permet
  de distinguer des calques qui partagent un nom. La convention d'arbre ci-dessus se retrouve donc gratuitement dans la timeline : une
  arborescence bien nommée = une timeline bien organisée. (La `Map` `elementTracks` reste à plat ; l'imbrication est reconstruite par le
  panneau à partir de l'arbre du Compo.)

## Vieux téléviseur dans Smode : import FBX, écran émissif, lumière d'écran simulée (R15, 31/10/2026)

Construit depuis un FBX Blender (`Apply Transform`, `FBX_SCALE_ALL` : mètres, Y up) pour un document Compo (« Old TV retro »).
- **`subGeometryToUse` désigne un nœud par son CHEMIN** : `"Old TV Root/TV Body"`, pas `"TV Body"` (un nom de nœud seul laisse le
  générateur en `error: could not retrieve the file information (have you deleted your file?)` alors que le fichier est trouvé et que
  `Scene3dFile.meshes` / `.vertices` sont corrects). Une valeur vide s'affiche `<ALL>` (tout le fichier). Les choix valides ne sont pas
  listés par l'API (`StringWithChoices` n'a que `get` / `set`) ; `Scene3dFile.importAsGroup3dLayer` demande deux arguments
  (`group3dImporterClass`, `targetParent`) que nous n'avons pas trouvés. Un nœud dont le parent est un Empty exige le parent dans le chemin.
- **`importAsGroup3dLayer` n'est pas appelable depuis Python (17/11/2026)** : la méthode est un objet Oil aux variables `self`
  (ObjectAddress), `group3dImporterClass` (**ClassObject**) et `targetParent` (ObjectAddress). Les classes d'import (chaînes des DLL)
  sont `GeometryLayerGroup3dLayerImporter` (GeometryLayers.dll, le « Import as 3D group » de l'interface) et
  `StageGroup3dLayerImporter` (Pipeline.dll). Impossible de fabriquer un ClassObject : une chaîne, une instance de l'importeur
  (`Oil.createObject("GeometryLayerGroup3dLayerImporter")` marche) ou son type Python sont refusés (« expected ClassObject ») ;
  `Oil.createObject("ClassObject")` en donne un vide, sans variable ; `Oil.getObject(espace, uid)` trouve des objets par id, pas des
  classes. Construire le groupe soi-même (point suivant).
- **Ce que construit « Import as 3D group »** (FBX de Blender, vérifié sur 14 pièces) : un `Group3dLayer` au nom du fichier ; dans
  ses `tools` une `MaterialBank` (sans nom) avec un `PBRSurfaceGeometryRenderer` par matériau du FBX, nommé comme dans le fichier ;
  par nœud FBX ayant des enfants, un `Group3dLayer` à son nom contenant un `NullLayer` « Null » (pour un Empty) puis ses enfants ;
  par nœud maillage, un `GeometryLayer` (label = nom du nœud) avec un `Scene3dFileGeometryGenerator` (même `file.path`,
  `subGeometryToUse` = chemin du nœud) et un rendu `ReferenceGeometryLayerUser` vers le matériau de la banque
  (`referencer.address.location` internalDirect, `directPointer`). Le `placement` de chaque calque = `Lcl Translation` du nœud
  (mètres : valeur FBX x `UnitScaleFactor` / 100), `Lcl Rotation` (degrés, même ordre X/Y/Z) et `Lcl Scaling` ; le générateur de la
  pièce a **`useLocalPlacement` à True** (la pièce dans son propre repère, le calque la place ; False, défaut d'un chargeur créé par
  script, sert à un objet « fichier entier »). L'unité du fichier est une échelle de toute la scène : appliquer `UnitScaleFactor` / 100
  aux nœuds RACINES seulement (position et échelle). L'export par défaut de Blender écrit en centimètres, la racine à l'échelle 100 et
  -90° en X : échelle de la racine 100 x 0,01 = 1, enfants tels quels. Vérifié sur un robot Blender à 4 niveaux (un maillage avec des
  maillages enfants, échelles non uniformes) : les matrices monde ainsi construites égalent `matrix_world` de Blender passé en Y vers
  le haut ((x, y, z) -> (x, z, -y)) à 1e-7 près, et la taille à l'écran est celle d'un import simple « fichier entier » du même
  fichier (SMODE ne convertit pas les sommets d'un FBX en centimètres : la pièce est dans ses unités brutes, l'échelle de la racine
  x l'unité donne les mètres). Le même arbre construit par script avec ces classes est identique.
- **Les angles d'Euler de SMODE = FBX XYZ** (`EulerAngles`, ordre par défaut) : R = Rz . Ry . Rx (vecteurs colonnes).
  `layer.worldMatrix` se lit en 4 lignes `x y z w` (chacune `.x .y .z .w`), vecteurs lignes, translation dans la ligne `w` ; elle reste à
  l'identité sur un élément non calculé (Compo à l'œil fermé). Ses matériaux : albédo = `TextureLayer3dColorizer` sur la texture
  DiffuseColor, sinon `Uniform3dColorizer` avec DiffuseColor ; émissif = EmissiveColor tel quel (EmissiveFactor ignoré) ; rugosité
  et métal à 0 (les textures de rugosité / métal que Blender met sur ShininessExponent / ReflectionFactor ne sont pas reprises).
- **Un FBX binaire se lit facilement en Python** (sans bibliothèque) : en-tête `Kaydara FBX Binary  \0`, version à l'octet 23
  (>= 7500 : en-têtes d'enregistrement sur 64 bits) ; un enregistrement = position de fin, nombre de propriétés, taille des
  propriétés, nom, propriétés typées (`Y C I F D L` ; tableaux `f d l i b` avec un en-tête de 12 octets ; chaînes `S R`).
  `Objects` (Model : nom `"<nom>\0\x01Model"`, type « Mesh » / « Null », enregistrements P de `Properties70`), `Connections`
  (`C "OO" enfant parent`, `C "OP" texture matériau "DiffuseColor"`), `GlobalSettings` (UpAxis, UnitScaleFactor). Fichiers de
  texture : `RelativeFilename` à côté du FBX, sinon le nom seul à côté.
- **Chemin Media Directory** valable pour le FBX et les images : `"Smode Files/Old TV retro/old_tv_v02_textured.fbx"` (copier les fichiers
  dans un sous-dossier du Media Directory ; liste des dossiers dans `%APPDATA%\Smode Compose\configurations\Data_15_9.configuration`) ;
  `reload.trig()` après une copie fraîche. Portable, contrairement à un chemin absolu `G:\...`.
- **Un chemin peut aussi revenir SANS le nom du Media Directory** : un chemin absolu donné à un chargeur FBX et à une image a été
  relu après la sauvegarde du projet sous la forme `"Old TV retro/old_tv_v02_textured.fbx"` (le fichier est dans
  `<Smode Files>\Old TV retro\`). Pour retrouver le fichier sur disque depuis `file.path.get()` : essayer `<nom>/reste` avec
  les noms des Media Directories, puis le chemin entier dans le dossier de chaque Media Directory ; ou demander à SMODE :
  `ref.file.get().nativeFile.get()` donne le chemin absolu. Troisième forme : un fichier du dossier du projet revient relatif à ce
  dossier (`"Textures/x.png"` pour `<dossier du projet>\Textures\x.png`) : essayer d'abord le dossier du projet.
- **Vider le chemin d'un fichier 3D ne le décharge pas** : `Scene3dFileGeometryGenerator.file.path.set("")` laisse à l'écran la
  géométrie déjà chargée. Donner au calque un chargeur neuf, vide (`layer.generator = Oil.createObject("Scene3dFileGeometryGenerator")`).
- **Pas de PBR quand seul l'albédo compte** : un `SurfaceGeometryRenderer` simple avec le seul composant Diffuse (`components.removeAt(1)`
  retire le Specular). **Surface émissive seule** = ce matériau avec `autoIlluminate.set(1.0)` (c'est un POURCENTAGE : 1.0 = totalement
  auto-éclairé, la surface ignore les lumières). `PBRSurfaceGeometryRenderer` a `albedo` / `roughness` / `metallic` / `emissive` / `normal`
  / `occlusion` en `OwnedPointer(Colorizer3d)` (`Uniform3dColorizer`, `Gradient3dColorizer`, `Texture3dColorizer`) mais
  `Texture3dColorizer.texture` prend une `Texture3d` volumique (par défaut `CheckerBoard3dTexture`) : **aucun colorizer d'image UV trouvé**,
  donc les cartes PBR image ne se branchent pas ainsi par script.
- **Les faces d'un maillage qu'un matériau dessine** : `side` (une `Enumeration`, `SurfaceSide`) sur `SurfaceGeometryRenderer` ET sur
  `PBRSurfaceGeometryRenderer` : `set(0)` = avant (par défaut), `set(1)` = arrière, `set(2)` = les deux (`str()` rend `front` / `back` /
  `both`, `set(3)` ne donne rien). Lu et écrit sans réserve sur le matériau d'une `MaterialBank` comme sur le renderer propre d'un objet
  (24/12/2026).
- **Partager une compo animée** : un `ReferenceTextureGenerator` pointé directement sur une compo (`location` 1 + `directPointer`) affiche une
  image FIGÉE (celle de sa création) et ignore la timeline. Utiliser `SharedElement(Compo)` (outil du compo, `content` = la compo ou un clone)
  et des références `address.location` 0, `address.elementPointer.set(se.getVariableByName("content"))`, `referencer.shared` True : le statut
  indique « Parameters are shared across all shared references » (normal). La compo est alors évaluée une fois, pilotée par le bloc de
  la timeline principale du calque qui la référence, et le calque, une map de matériau et une map de lumière montrent la même animation.
  Après modification d'un matériau, `layer.renderer.referencer.reloadInstance.trig()` sur le calque de géométrie.
- **Cacher un calque pilote** : un calque dont le bloc doit piloter une compo partagée ne se cache pas avec `activation.set(False)` ni
  `renderer.opacity.set(0)` (le bloc le réactive / remet l'opacité) ; le ranger hors champ avec `renderer.placement.position.x.set(6.0)`.
- **Les textures émissives n'éclairent pas la scène dans Smode** : simuler la lueur avec une `PointLight` juste devant la vitre et
  `directionalMap = EquirectangularDirectionalMapGenerator` (`generator` = une compo 2048 x 1024 = 360 x 180°, `orientation`
  `EulerAngles`) où la texture occupe un cône (170° de large, 4:3, plus une couleur ocre douce en fond de map pour que les surfaces
  rasantes s'éclairent un peu). `orientation.y = pi` oriente la map vers l'avant (+Z, le téléviseur regarde +Z dans Smode après la
  conversion Blender). `attenuation.interval` vaut par défaut (5 m, 10 m) : pas d'atténuation à proximité. Une lueur éclaire à peine une
  surface coplanaire à la vitre (angle rasant) : boutons, grille et antenne l'attrapent, la façade du meuble à peine ; intensité 8 sur une
  texture d'interface surtout sombre.
- Autres classes trouvées : types de `PointLight.directionalMap` `UniformDirectionalMapGenerator`, `EquirectangularDirectionalMapGenerator`
  (`generator`, `orientation`, `mirror`, `cylindricalDistort`, `topSmoothing`, `bottomSmoothing`), `ReferenceDirectionalMapGenerator`.
- Un document Compo enregistré sous un nouveau nom comme « projet » reste un **Compo** pour le pont (`script.project` n'existe pas) :
  `engine.content.customContent.get()` est le document ouvert (`is script.parentElement` vaut True).

## Particules (R15, 31/10/2026)

- **Les fichiers `.compo` disent « Node » là où l'API Python dit « Geometry »** : `ParticlesNodeGenerator` = `ParticlesGeometryGenerator`,
  `SpritePointsNodeRenderer` = `SpritePointsGeometryRenderer`, `PointAttributesNodeModifier` = `PointAttributesGeometryModifier`,
  `AgeVertexMask` = `AgeGeometryMask`. `createObject` échoue sur les noms du fichier. Les autres classes gardent leur nom : `GravityField`,
  `TurbulenceField`, `AttractorField`, `VortexField`, `EventParticleRule`, `PlanePositionSampler`, `LinePositionSampler`,
  `PointPositionSampler`, `RandomDirectionSampler`. Les exemples officiels sont du texte brut dans
  `<Smode>\packs\Features\Particles\*.compo` (champs, règles, sprites, collision, colorize) : le moyen le plus rapide d'apprendre un montage.
- Structure : `GeometryLayer` avec `generator = ParticlesGeometryGenerator` et `renderer = SpritePointsGeometryRenderer` (affectation
  directe). Générateur : `emissionParameters` (`rate`, `lifeTime`, `speed`, `initialCount`, `preSimulationQuality`, `maximumCount`,
  `particlesCount` = nombre vivant, lecture seule), `fixedUpdateRate` (`.enabled`, `.value` ; les exemples l'activent à 60), `positions`
  (un sampler), `fields` et `rules` (OwnedVectors), `modifiers`. Rendu : `maps[0]` est déjà un `ImageFileTextureGenerator`
  (`.file.path.set("Standard Pack/Texture/Particle/Dot White b.png")`), `size.objectSpaceSize.width/height`.
- Fondu selon l'âge : `PointAttributesGeometryModifier` avec `selector = AgeGeometryMask` et `opacity` = une `KeyframeFunction`
  (`.keyframes`, chacune avec `.position` 0..1 = âge et `.key` = valeur ; cloner une clé et `append` pour en ajouter).
- **Couleur / opacité selon l'âge, par script (R15, 15/11/2026)** : `PointAttributesGeometryModifier.color` est une
  `KeyframeFunction(Percentage, HsvColor)`, `.opacity` une `KeyframeFunction(Percentage, Percentage)`. Les clés créées par
  `Oil.createObject("Keyframe(Percentage, HsvColor)")` ont des interpolateurs **Step** : une couleur puis un saut. Mettre
  `linkInterpolators = False` et `inputInterpolator` / `outputInterpolator = Oil.createObject("LinearKeyframeInterpolator")`.
  **Le viewer 3D montre les particules sans les fondus d'opacité** : un dégradé sur toute la vie avec de longs fondus ne
  montre au rendu 2D que son milieu (mélange des deux couleurs). Tenir la couleur de naissance jusqu'à la fin de
  l'apparition, atteindre la couleur de fin au début de la disparition. En mélange additif, des milliers de particules
  superposées ignorent presque un fondu alpha et additionnent leurs couleurs (rose + vert = beige) : faire aussi glisser la
  couleur vers le noir.
- **Émetteurs et directions** : `positions` = `PointPositionSampler`, `LinePositionSampler` (`segment.begin/end`),
  `PlanePositionSampler` (`size`, `linked` d'abord ; `placement`), `SpherePositionSampler` (`sphere`, `penetration`),
  `BoxPositionSampler` (`size`). `emissionParameters.directions` = `RandomDirectionSampler`, `ParallelDirectionSampler`
  (`direction`, `spread`), `NormalDirectionSampler`, `TargetDirectionSampler` (`target`, `mode`). **`Direction3d.theta` est
  l'angle depuis la verticale HAUTE** (pi = vers le bas, comme l'exemple des pétales), `phi` le cap : (0, 0) pointe vers le haut.
- Sprites du Standard Pack : `SpritePointsGeometryRenderer.maps[0].file.path.set("Standard Pack/Texture/Particle/<nom>.png")`
  (Dot White a/b/c, Circle Soft a/b/c, Blur a/b/c, Cloud, Disc, Diam a, Star1-4, Shimer 01-03, Rainbow Flare, Erable, Oak...).
  Un `TurbulenceField` a son propre transport (son bruit bouge) : créé par script, il lui faut aussi un nouveau `StandalonePlayer`.
- **Le générateur a son propre transport, un `StandalonePlayer` (`generator.transport.player`), indépendant de la timeline principale.**
  Aucun bloc sur la timeline principale n'est nécessaire (ne pas en ajouter pour un système de particules). Paramètres : `launchMode`
  restartWithActivation, `automateTransport` vrai, `looping`, `speed`, `targetLength`.
- **PIÈGE : le player livré avec un générateur créé par script ne démarre jamais.** `transport.state` reste `finalized`, position 0,
  `particlesCount` 0, même après un cycle d'`activation`, `transport.reset.trig()` ou `transport.play.trig()`, alors que le même montage
  fait dans l'interface tourne. Correctif testé : `t = generator.transport; t.player = Oil.createObject("StandalonePlayer"); t.play.trig()`
  (état `ready` juste après l'affectation, `playing` à l'appel suivant : 195 particules à 1,95 s). « Remove standalone » puis remise du
  player dans l'interface marche aussi. Vérifier avec `transport.state` / `transport.position` dans un appel SUIVANT.
  Depuis un agent « At Every Update » (14/11/2026), un `play.trig()` dans le même appel que l'affectation ne suffisait pas : laisser
  quelques frames au nouveau player dans l'arbre, puis `play.trig()` (état 0 ready, 1 playing, 2 paused, 3 finalized).
- Champs : `GravityField.force`, `TurbulenceField` (`intensity`, `forceStrength`, `positionStrength`, `velocityStrength`, `noise`,
  `curlNoise`, `transport` propre), `AttractorField` (`position`, `power`, `disperser`), `LorenzAttractorField` (`center`, `scale`,
  `rho`, `sigma`, `beta`, `positionStrength`), `VortexField` (`strength`, `attraction`, `attenuation`, `placement`), `FrictionField`
  (`coefficient`). Tous ont `intensity` et `masks`.
- **Mise à jour du piège du player** : `transport.play.trig()` dans le MÊME appel que l'affectation laisse l'état à `ready` ; le déclencher dans
  un appel SUIVANT. Déplacer le calque dans une autre compo (interface) remet le player à `ready` / 0 particule : même correctif. Les valeurs lues
  dans un appel sont figées : échantillonner sur plusieurs appels.
- **Règles et groupes** (confirmé par l'utilisateur, 03/11/2026) : une `EventParticleRule` = `condition` + `groupFilter` (`.enabled`, `.value` ; le
  `[n]` affiché dans l'interface) + `actions`. Conditions : `AgeParticleCondition` (`threshold` 0..1), `CollisionParticleCondition`
  (`collidables`), `NullParticleCondition` (toujours vraie : sert à appliquer une action par groupe). Actions : `BounceParticleAction`
  (`restitution`, `friction`, `traversalChance`), `EmitParticleAction` (`numParticles`, `lifetime`, `speed`, `directions`,
  `inheritParticleSpeed`, sous-`actions`), `ColorizeParticleAction` (`color`, une `HsvColor`), `ChangeGroupParticleAction` (nom interface
  « Increase Group by » ; `value`, `incremental`). **Le groupe ne change que par `ChangeGroupParticleAction`** (pas implicitement), et un
  `EmitParticleAction` doit l'avoir dans ses propres `.actions`, sinon les particules émises restent dans le groupe du parent et redéclenchent la
  même règle (boucle). Un groupe par génération (arbre, cascade) ; couleur par groupe = `ColorizeParticleAction` sous une `NullParticleCondition`.
- **Deux familles** : un calque générateur de particules (émetteurs simples : samplers plan / ligne / point) ou un
  `EmitParticlesGeometryModifier` sur n'importe quel objet 3D (mêmes `emissionParameters`, `fields`, `rules`, `fixedUpdateRate`, `transport` propre).
  Son `operatorMode` (`GeometryOperatorMode`, paramètre « Advanced » de l'interface) : 0 replace, 1 append, 2 prepend ; **replace remplace la
  géométrie entrante par les particules émises** (la trace du générateur disparaît), append garde les deux.
- **Émettre depuis plusieurs objets d'un fichier** : un seul `GeometryLayer` qui charge le fichier 3D entier (`Scene3dFileGeometryGenerator`, sans `subGeometryToUse`), référencé pour l'émission, émet depuis tous ses objets, alors qu'un groupe 3D importé est un calque par pièce (observé à l'écran avec un FBX Blender, 01/12/2026).
- **`GroupGeometryGenerator`** (variables lues sur une instance non attachée, 30/11/2026) : `generators` (`OwnedVector(GeometryV9Generator)`, vide à la création), `modifiers`, `merger`, `joiner`, `mergeOpacity`, `normalsBlend`, `texCoordsBlend`, `placement`, `inverse`, `distanceOffset`, `sourceElements`, `sourcePointers`. **Piège (même jour)** : un groupe de 8 `ReferenceGeometryV9Generator` sur des maillages importés (chacun avec modifiers Scale et Placement), suivi d'un `EmitParticlesGeometryModifier` sur le groupe, a laissé SMODE compiler des shaders sans fin, encore après fermeture et réouverture du projet : il a fallu quitter SMODE. La part responsable n'a pas été isolée.
- Limites : `rate` x `lifeTime` doit rester sous `maximumCount` (1e6) : un `rate` de 1e10 a donné `particlesCount` 0. Rendus : `SpritePointsGeometryRenderer`,
  `SimplePointsGeometryRenderer` (`size` en px, le plus léger), `ThickLinesGeometryRenderer`. `MotionLinesGeometryModifier`
  (`steps`, `limitLength`, `maximumLength`) dessine le TRAJET PASSÉ de chaque particule en mouvement ; `ConnectPointsGeometryModifier` est un graphe de
  proximité (toutes les voisines dans la fenêtre), pas une polyligne : très lourd (4 fps à rate 6000, 1 mm). Pour une trace continue : assez de
  particules et un sprite plus gros que l'espacement.
- Des clés ajoutées par `clone()` + `append()` sur une `KeyframeFunction` se sont retrouvées hors de l'ordre des positions (0, 1, 0,5) et seule la couleur
  du milieu s'affichait ; les trier par position a corrigé (non confirmé à l'écran). La couleur par groupe est plus fiable.

## Masques 3D et effets de rendu (R15, 03/11/2026)

- `renderer.effects` peut contenir `GeometryMaskDiscardFragmentModifier` (« 3D Discard » : `invert`, `threshold`, `masks` ; binaire, `invert` fait un
  trou dans le volume du masque) et `GeometryMaskAlphaFragmentModifier` (« 3D Alpha » : `masks` seulement, multiplie l'alpha par la valeur du masque : doux).
- Masques : `BoxGeometryMask` (`size`, `placement`, `exponent`, `roudness`, `roudnessRadius`), `SphereGeometryMask`, `CylinderGeometryMask`
  (`capsulify`), `LinearGeometryMask`, `NoiseGeometryMask` (`transport` propre), `FresnelGeometryMask` (`exponent` 5, `ratio` 1 ; utilise les
  normales, mauvais sur un maillage très déformé), `RandomGeometryMask`, `FunctionGeometryMask`, `TextureLayerGeometryMask`, `ColorGeometryMask`,
  `AgeGeometryMask`. Pas de feather explicite : `exponent` adoucit le bord (0 = bord dur, confirmé par l'utilisateur).
- `Displace` déplace les sommets le long de leurs normales (les faces d'un cube se séparent) ; `Transform3d` + un masque (noise) module la force de la
  transformation point par point. Plusieurs copies d'une compo : un `GroupTextureRenderer` contenant N `SingleTextureRenderer` réaffiche UN seul rendu de compo.

## Cues de fonction : animation automatique sans la timeline principale (R15, 03/11/2026)

- Interface : clic droit sur le PARAMÈTRE à animer : Smode crée la bonne `FunctionCue` (type `Meters`...) déjà liée, min/max dans l'unité du paramètre,
  `launchMode` restartWithActivation (démarre seule). Le menu des éléments (Animation > Footage Cue / Timeline / cues de contrôle) ne les propose pas.
- Script : `Oil.createObject("FunctionCue(Meters)")` (`FunctionCue` seul est abstrait), `cue.function = Oil.createObject(
  "ParametricScalarFunction(Seconds, Meters)")` (`None` par défaut), `function.shape = LinearRampFunctionShape | NoiseFunctionShape`
  (`frequency` 10, `contrast`, `type` 0 simplex / 1 perlin), `function.parameters` (`minimum`, `maximum`, `period`, `phase`, `offset`,
  `wrapMode`, `repetitions`), `cue.parameters` (`looping`, `targetLength`, `speed`, `launchMode`), `animationBank.animations.append(cue)`,
  `cue.targets.append(ParameterLinkTarget)` avec `.target.set(param)`, puis `cue.transport.play.trig()` dans un appel suivant.
- **Toutes les formes exigent `phase` = 0,5** (`phase` est un `Percentage` ; mesuré sur toutes les formes ci-dessous, 24/11/2026, la tête
  de lecture de la cue déplacée pas à pas sur une `period`) : la forme est alors jouée en entier sur une période, comme sa courbe habituelle
  (`LinearRamp` de min à max, `Sinus` min -> max -> min, `Triangle`, `Square` min puis max à mi-période, les courbes in-out de min à max).
  Avec la phase à 0, chaque forme ne joue **que sa seconde moitié, étirée sur la période** : `LinearRamp` part du milieu à demi-pente,
  `Sinus` et `Triangle` descendent du max au min, les courbes montent depuis le milieu. Avec la phase à 0,25 un `Sinus` monte sur le
  premier quart et redescend sur le reste : la phase n'est pas un simple décalage dans le temps. Une `FunctionCue(Percentage)` borne sa
  sortie à 0..1 (`Back`, `Elastic` perdent ce qui dépasse). Relire les paramètres ne prouve rien : mesurer la sortie. `wrapMode` 1
  repeat = retour brutal (retour de faisceau).
- Un `Parameter` lié NE retransmet PAS à ses propres cibles quand une cue écrit dans sa `.value` (le lien ne réagit qu'à un changement venu de l'interface) :
  lier la cue directement à la cible finale. `timeline.parameterTracks` est une Map (`.items()`, pas d'index) : neutraliser une piste avec
  `function.keyframes.clear()` + `activation.set(False)`.
- Mise en correspondance : `RemapLinkModifier` (`inputRange`, `outputRange` = `Interval(Real)`) dans `ParameterLinkTarget.modifiers` (testé : sortie
  0,5..0,5 fige la cible) ; `FunctionLinkModifier(Percentage, Meters)` se crée avec ses types entre parenthèses. Une cue dans l'unité de la cible est plus simple.
- Cadre de 4 m de haut : `AffineCamera` à la distance 3,4641, fov vertical 60° (1920x1080) : 25 % depuis le haut = +1 m.
- **Ce que fait le clic droit (lu sur un vrai projet, 23/11/2026)** : une `AnimationBank` au `label` VIDE dans les `tools` du Show (l'arbre
  l'affiche « Animations »), qui contient une `FunctionCue(Angle)` au `label` vide elle aussi (l'arbre la nomme « Loop <élément> <réglage> → X »),
  `function` `ParametricScalarFunction(Seconds, Angle)` (`minimum` 0, `maximum` 2π en radians, `period` 3, `phase` 0,5, `wrapMode` 1),
  `cue.parameters` : `launchMode` 1, `looping` True, `targetLength` = la période, `automateTransport` True. Un `ParameterLinkTarget` (label vide)
  sous la cue.
- **`FunctionCue(<T>)` / `ParametricScalarFunction(Seconds, <T>)`** existent pour `Angle`, `Real`, `Percentage`, `SignedPercentage`,
  `UnboundedPercentage`, `Meters`, `PositiveMeters`, `PositiveReal`, `StrictlyPositiveReal`, `Integer`, `PositiveInteger`, `Seconds`, `Boolean`
  (pas pour `Density`, `Opacity`, `AlphaComponent` : « unknown Oil type name »). Prendre la classe de la variable cible (`var.getOilClassName()`).
- **`function.parameters.wrapMode`** (`FunctionWrapMode`, les trois de SMODE) : 0 clamp (une fois, puis tenu à la fin), 1 repeat, 2 mirroredRepeat
  (aller-retour). La fonction ne voit le temps au-delà d'une période que si la cue dure plus longtemps : pour l'aller-retour, `targetLength` =
  2 périodes. **`cue.parameters.playMode`** (`CuePlayMode`) : 0 forward, 1 backward, 2 pingPong, 3 reversePingPong (`toString()` donne les
  noms ; pas pour `launchMode`).
  **Ce que montre l'UI de la cue, c'est `playMode` (+ `looping`)** (23/11/2026) : un aller-retour fait par la fonction (`wrapMode` 2 sur une
  cue de 2 périodes) bouge bien, mais le contrôle de la cue reste affiché en lecture avant, en boucle. Pour un aller-retour lisible dans SMODE :
  `playMode` 2 (pingPong), `looping` True, `wrapMode` 1 (repeat), `targetLength` = 1 période ; une fois : `playMode` 0, `looping` False,
  `wrapMode` 0 (clamp).
  **Changer `playMode` / `looping` / `targetLength` pendant la lecture ne s'applique qu'au prochain départ** : `transport.reset.trig()` puis
  `transport.play.trig()` dans le même appel relancent la cue du début (l'équivalent de la couper puis la réactiver dans l'UI). **Ne pas
  relancer d'office une cue qui ne joue pas** : une cue sans boucle arrivée à sa fin a `transport.playing` False ; un `play.trig()` la
  repart du début (sa timeline passe en bleu puis recommence) ; ne relancer d'office que les cues en boucle.
- **Formes** (`Oil.createObject("<Nom>FunctionShape")`) : `LinearRamp`, `Sinus` (0 -> 1 -> 0), `Triangle`, `Square`, `Noise` (`frequency`,
  `contrast`, `type`, `seed`), `WhiteNoise` (`seed`), `Sigmoid` (`smoothing`), les easings `Sine`, `Quad`, `Cubic`, `Quart`, `Quint`, `Expo`,
  `Circ`, `Back`, `Elastic`, `Bounce` (chacun avec `easeIn` / `easeOut`, tous deux True), `SuperFormula` (`a`, `b`, `n1`..`n3`), `MidiKeyboard`.
- **Trouver ce qui anime un réglage** : `linkTarget.target.get()` rend le MÊME objet Python que la variable lue sur l'élément
  (`t.target.get() is layer.placement.orientation.x` vaut True, un autre axe False) : parcourir les `targets` des cues de chaque `AnimationBank`
  et des paramètres de chaque `ParameterBank` (tools du Show, tools des conteneurs) et comparer avec `is`.


## Multiplier un système de particules : élément partagé, Instantiate, rendus en points (R15, 03/11/2026)

- **Élément partagé** : le générateur de particules peut vivre dans un `SharedElement(GeometryV9Generator)` (dans `compo.tools`, `.content` = le
  générateur) et le calque utilise un `ReferenceGeometryV9Generator` (`.referencer` : `address`, `shared` True, `localElementSpace`,
  `reloadInstance` ; ses propres `modifiers`). La simulation est calculée une seule fois ; cloner une référence fonctionne (statut success ;
  `directPointer` reste `None`, la location est `internalIndirect`).
- **Connect Points sur un système de particules gardé dans son propre calque (R15, 22/11/2026)** : un second `GeometryLayer` dont le générateur
  est un `ReferenceGeometryV9Generator` visant l'emplacement du générateur du calque de particules (`location` 0, `elementPointer` =
  `layer.getVariableByName("generator")`, sans élément partagé), avec un `ConnectPointsGeometryModifier` (`operatorMode` 0 replace) dans
  les `modifiers` de la référence et un `ThickLinesGeometryRenderer`, dessine le plexus par-dessus les particules **seulement avec
  `referencer.shared` True**. Avec `shared` False, la référence fait sa propre copie du système de particules et rien n'est dessiné, tous
  les statuts en success. Les lignes prennent les couleurs des particules (couleurs des sommets ; la couleur de la `map` du rendu les
  multiplie). Le même plexus marche aussi dans un seul calque : `EmitParticlesGeometryModifier` puis `ConnectPointsGeometryModifier`
  (replace) dans les `modifiers` d'un générateur, le rendu un `GroupGeometryLayerUser` dont les `renderers` contiennent un
  `ThickLinesGeometryRenderer` et un `SimplePointsGeometryRenderer`. `ConnectPointsGeometryModifier` : `distance`
  (`Interval(PositiveMeters)`, 0..0,1 par défaut), `segments`, `maximumLinesCount` (1e6), `generateTriangles`, `maximumTrianglesCount`,
  `operatorMode`, `intensity`, `masks`.
- **`InstantiateGeometryModifier`** (Opérateurs) : `generators` (OwnedVector, références acceptées), `referential`, `selector` (un
  `RandomGeometryMask` qui choisit quel générateur va à quel sommet), `masks`, `intensity`. **Une copie par sommet de la géométrie entrante** :
  `SegmentGeometryGenerator.precision` n donne n+1 sommets (precision 3 = 4 systèmes de particules, confirmé), un `PlaneGeometryGenerator`
  `precision` (`Precision2d`, `uniform` à False avant `x`/`y`) donne (x+1)(y+1). `referential` (`ReferentialChoice` : 0 vertex, 1 world,
  2 camera, 3 sphericalCamera) est le repère d'ORIENTATION de chaque copie, pas sa position : avec `vertex`, déplacer le dernier point d'un segment
  fait tourner le repère. Un Instantiate neuf contient déjà un `BoxGeometryGenerator` par défaut dans `generators` : `removeAt(0)`.
- **« No Lines Adjacency information in geometry »** (croix rouge sur le calque) : un `ThickLinesGeometryRenderer` sur de la géométrie de points
  (particules). Utiliser un `SimplePointsGeometryRenderer` (`size` en px, le plus léger) ou ajouter un `MotionLinesGeometryModifier` après l'Instantiate
  (statut passé à success ; non jugé à l'écran). L'erreur masquait le fait que l'instanciation par sommet fonctionnait.
- `DemultiplyGeometryModifier` (`instances`, `strength` en m, `differentiation`, `interval`, `noise`, `transport` propre) duplique la géométrie N fois,
  décalée par du bruit : 100 copies de 10 000 points en rendu de points sont restées légères.
- **Direction d'émission** : `TargetDirectionSampler` (`target`, `spread`) tire toutes les particules vers un point (défaut 0,0,0) : un flux de
  particules de la position du calque vers la cible. La position de l'émetteur = le placement du calque (+ celui du sampler). Une `TurbulenceField`
  N'A PAS de position : elle remplit l'espace (curl noise, `noise.scale` = taille des motifs). `positionStrength` déplace directement les particules
  (visible) ; `forceStrength` 356 avec une vitesse 10 ne montrait rien car les particules sortent d'un cadre de 4 m en une fraction de seconde. Le caractère
  local ou monde de `AttractorField.position` n'est pas testé.
- Rendu validé (utilisateur : « très beau ») : plan 4,46 x 2,4 m, precision 50 x 50 (2601 sommets), 3 références vers 3 variantes de couleur choisies par
  le sélecteur aléatoire, système partagé rate 1000 / lifeTime 2 / speed 0,2 / turbulence (force 100, position 1, vitesse 1) / couleur et opacité selon l'âge
  / 4 règles, environ 5 millions de points en `SimplePointsGeometryRenderer`, feedback + flou sur la compo (non mesuré en fps).

- **Remplir une forme (texte) d'instances : masque AVANT l'Instantiate** (validé par l'utilisateur, qui l'a refait à la main). Sur le plan, placer un
  `RandomPointsGeometryModifier` (`count`, `seed`, `masks`, `operatorMode` ; l'exemple officiel est « Random Points Modifier (on a Plane) ») avec un
  `TextureLayerGeometryMask` dans SES `masks` (`generator` = une copie d'une sous-Compo contenant un calque de texte ; il accepte une `Compo`), puis
  l'`InstantiateGeometryModifier` après lui (`modifiers.insert(0, randomPoints)`). Les points ne tombent que dans les lettres et chacun reçoit un
  système. Mettre le même masque dans les `masks` de l'Instantiate, ou un `MaskTextureModifier` 2D (`TextureLayerTextureMask`, `ChannelColorSelector`
  canal 1 luminance + `multiplyByAlpha`) sur la compo, marche mais ne fait que découper l'image : de longs brins noient les lettres. Il n'existe pas de
  modifier « supprimer des points par masque » dans les exemples ; Random Points + masque joue ce rôle.
- Garder des brins plus courts que l'épaisseur d'un trait de lettre (`lifeTime` ~0,5, `positionStrength` de turbulence plus faible) ; un plan debout face à la
  caméra est tourné de 90° autour de x. **Animer la `seed`** avec une `FunctionCue(PositiveInteger)` (rampe 0..205 sur 3 s, vitesse 0,08, en boucle, cible =
  `randomPoints.seed.value`) re-sème les points dans les lettres : les brins « repoussent » (non vu par Claude, rapporté par l'utilisateur).
- Modifiers de géométrie trouvés dans les exemples officiels : Repeat, Transform3d, Displace, Colorize, ColorizeFunction, Instantiate, Scale, ScaleFunction,
  UVTransform, UVCameraMapping, Rotate, ExtrudeShape, Mirror, Opacity, SolidifyPath, EmitParticles, PositionNoise, PointAttributes, RandomPoints,
  Quantize, ColorizeTextureLayer, TransformTriangles, ConnectPoints, Group, Compute, MotionLines, Demultiply, Spherify.

## Particules : texte en sable, liens de banque, lire les erreurs (R15, 05/11/2026)

- **Lire un message d'erreur complet** : `obj.liveStatus.toString()` est tronqué (`error: Ran...`) ; `obj.liveStatus.success.toString()` donne le texte
  entier. C'est ainsi qu'a été trouvé le point suivant.
- **`TextGeometryGenerator` est un contour (spline), pas une surface** : un `EmitParticlesGeometryModifier` dessus échoue avec « Random emission is not
  implemented in geometries of type Text Spline Geometry ». Pour émettre depuis un mot : `PlaneGeometryGenerator` -> `RandomPointsGeometryModifier` avec un
  `TextureLayerGeometryMask` (`generator` = une `Compo` contenant un `TextLayer`) -> `EmitParticlesGeometryModifier` (`operatorMode` replace) ->
  `PointAttributesGeometryModifier` (opacité selon l'âge). Tous les statuts success, grains produits.
- **Un `CircleGeometryGenerator` est aussi un contour** (22/12/2026) : un `ReferenceGeometryV9Generator` dessus avec des modifiers
  Scale et Placement puis `EmitParticlesGeometryModifier` (`operatorMode` replace) donne le statut `error: Random emission is not
  implemented in geometries of type Vertex Modified Geometry` (lu par `liveStatus.success.toString()`) : aucune particule ne naît.
  Pareil pour les autres courbes (Segment, Rectangle, Étoile, Hélice). Pour émettre il faut une surface (ou un nuage de points fait
  par `RandomPoints` sur une surface).
  Essayé sur un cercle (22/12/2026) : un `SolidifyPathGeometryModifier` avant l'émission réussit mais donne une `Operator Geometry`,
  sur laquelle l'émission aléatoire n'est pas implémentée non plus (même erreur), et un `RandomPointsGeometryModifier` derrière
  échoue avec le même message : aucune chaîne de modifiers ne fait émettre un chemin. Les samplers de position de SMODE sont
  Point, Line, Plane, Sphere, Box et Cylinder (les exemples de `packs/Features/Particles` n'en utilisent pas d'autre) : un anneau
  est un `CylinderPositionSampler`, pas une géométrie.
- Un `Compo` créé par `Oil.createObject("Compo")` a une **résolution 0 x 0** : mettre `processor.resolution.linked` à False, puis `width` / `height`
  (1920 x 1080) avant de l'utiliser comme source de masque. `LocalTextGenerator` : `text` (défaut « SMODE »), `style.size` (px), `style.bold`,
  `style.foreground` (`HsvColor`, `red`/`green`/`blue`).
- **Sable emporté par le vent** (vérifié à l'écran) : grains émis en rafale (`rate` 50000 puis 0 par une clé Step à 0,6 s), `speed` 0, `lifeTime` 9 +- 1,5,
  `SimplePointsGeometryRenderer`. **Un `GravityField` utilisé comme vent est une force UNIFORME : tous les grains partent d'un bloc.** La dissolution
  progressive vient d'un `TurbulenceField` à bruit de petite échelle (`noise.scale` 0,25 m, `octaves` 2, `forceStrength` 24, `positionStrength` 1,0) avec un
  vent faible et un `FrictionField` : le mot s'effrite par le haut puis s'étale en nuage. L'`intensity` d'un champ est animable (rampe linéaire de 3 à 5 s).
- Timeline d'un tel système : `createKeyframe` sur `emissionParameters.rate` (Step garde la valeur), sur l'`intensity` de chaque champ ; un bloc de calque de
  12 s en boucle relance l'émetteur (`restartWithActivation`) à chaque tour. Pour remplacer des pistes : `elementTracks.clear()` et `parameterTracks.clear()`
  D'ABORD, puis supprimer le calque. Sauter dans la boucle après la fenêtre d'émission donne un écran vide (les grains ne sont émis que pendant les 0,6 premières secondes).
- **Liens de banque** : `Parameter(Trigger)` -> `manualEmit.emitNow` fonctionne (un Kick a émis 1601 particules) ; une plage de `RemapLinkModifier` inversée
  (begin > end) s'écrase sur une seule valeur, utiliser begin < end avec `inverse` à True ; les liens d'une banque neuve ne s'appliquent qu'après
  `parameter.applyNow.trig()` ; une palette par paliers = `FunctionLinkModifier(Percentage, Angle)` dont la `KeyframeFunction(Percentage, Angle)` démarre avec
  0 clé (créer des objets `Keyframe(Percentage, Angle)` à la main, Step par défaut) pilotant la `hue` d'un `HueSaturationLuminanceTextureModifier` placé EN PREMIER dans les effets de la compo.
- **Piloter un bouton `Oil.Boolean` d'un Script depuis une banque (R15)** : un `Parameter(Trigger)` relié au réglage avec un
  `SetConstantLinkModifier` à True (à False par défaut, le clic ne fait rien) ; le Script remet son bouton à False, chaque clic
  est donc un nouveau passage False -> True. Un `Parameter(Boolean)` (on / off) relié à un tel bouton demande deux clics.
  Un Trigger de banque se déclenche en Python par `p.value.trig()`.
  Construit par script (17/11/2026) : SMODE n'ajoute pas le modifier, l'ajouter au **paramètre**
  (`p.modifiers.append(Oil.createObject("SetConstantLinkModifier"))` ; un `ParameterLinkTarget` a aussi ses propres
  `modifiers`, voir *Parameter banks liées à un Script*). Son
  `value` est un `ObjectOwnedPointer`, `None` tant qu'on ne lui donne pas d'objet : `v = Oil.createObject("Boolean"); v.set(True);
  m.getVariableByName("value").set(v)`. Cible du lien = le réglage du Script lui-même (`target.target.set(tool.monReglage)`).
  **Piège** : créer le lien (ou le refaire) pousse aussitôt le True dans la cible, comme un clic : un Script qui agit sur ses
  réglages-boutons doit les ignorer quelques images après la création des liens, et après le chargement du projet.
- **Voir le rendu** : le viewport peut être capturé (voir « Vérifier visuellement ») : deux scripts PowerShell (rectangle de la fenêtre + `CopyFromScreen` : une capture simple, et une planche de contact du
  viewport à intervalle fixe, qui refuse de capturer si Smode n'est pas au premier plan) ; la fenêtre Smode peut être à des coordonnées négatives (-8,-8).
- Un set VJ à 4 systèmes (MotionLines + feedback + flou en 1080p, quatre systèmes actifs à opacité 0) tournait à environ 10 fps sur la machine de l'auteur (rapporté,
  non mesuré par script) : lire les ms / fps de la barre d'état avant de garder un tel set.

### Calque de lignes sur une référence partagée : deux erreurs et leur cause (R15, 23/11/2026)

- **« Could not find target element »** sur le `liveStatus` d'une `ReferenceGeometryV9Generator` (ici sous un
  `ConnectPointsGeometryModifier`) : l'élément visé a été supprimé. SMODE ne re-cible pas la référence vers un autre élément du
  même nom (une copie restée dans le projet) : il faut reposer la cible (`elementPointer`) ou refaire le calque. Cas vécu :
  des copies en double d'un calque de particules supprimées, la référence pointait sur l'une d'elles.
- **« No Triangles information in geometry »** sur le `liveStatus` du **renderer** : un renderer de surface (rendu de
  triangles) posé sur une géométrie qui n'a que des points ou des segments (particules, lignes de Connect Points). Remettre un
  renderer de points / lignes (`ThickLinesGeometryRenderer`, `SimplePointsGeometryRenderer`). Le même texte peut venir de
  l'échantillonneur de position d'un émetteur (voir plus haut) : lire l'objet fautif dans le chemin du statut.

### Émettre des particules depuis un objet 3D qui bouge et change (R15, 23/11/2026)

Montage : un `GeometryLayer` dont le générateur est une `ReferenceGeometryV9Generator` visant l'emplacement du générateur d'un
autre calque (`location` 0, `elementPointer` = `layer.getVariableByName("generator")`), avec un `EmitParticlesGeometryModifier`
(`operatorMode` 0, remplacer) dans les `modifiers` de la référence : les particules naissent sur la surface de l'objet, l'objet
garde son propre calque.

- **`referencer.shared` doit être à True.** Avec `shared` à False, la référence fait sa propre copie du générateur, figée telle
  qu'elle était : les réglages changés ensuite sur l'original (le `ringRadius` d'un tore, la `precision`, la taille de
  n'importe quel générateur de maillage) ne sont pas vus par les particules. Avec `shared` à True, ils sont suivis tout de
  suite, et les modifiers de la référence ne touchent pas le calque d'origine (comme pour Connect Points plus haut).
- **L'échelle d'un calque 3D est `layer.placement.size`** (`PositionOrientationSize3dPlacement` : `position`, `orientation`,
  `size`, un `Size3d(Real)` avec `linked`). Il n'y a pas de `placement.scale` sur un calque 3D : `getattr` échoue ; détacher
  `linked` avant d'écrire un seul axe.
- **Laisser l'échelle de l'objet émetteur à 1 et le dimensionner par ses propres réglages** (vu sur un tore, 24/11/2026).
  Avec une échelle du calque sous 1, les particules ne suivent plus les changements du maillage : elles ne s'y adaptent
  plus. Garder l'échelle à 1 et régler la forme par son générateur (`TorusGeometryGenerator.ringRadius` et `.thickness`).
- **Ne pas suivre l'objet en déplaçant le calque de particules.** Recopier le placement de l'objet sur le calque de particules
  déplace tout le nuage, particules déjà nées comprises : pas de traînée, le nuage saute avec l'objet. Déplacer plutôt la
  géométrie émettrice, par des modifiers placés avant l'`EmitParticlesGeometryModifier`, et laisser le calque de particules à
  l'origine :
  - `ScaleGeometryModifier` : `.scale` est un `Size3d(Real)` (`x`, `y`, `z`, `linked` à True par défaut) ;
  - `PlacementGeometryModifier` : `.placement` est un `PositionOrientation3dPlacement` (`position`, `orientation`, pas de
    taille ; `operatorMode` 0).
  Ordre dans `modifiers` : Scale, Placement, Emit Particles. Écrits à chaque image depuis le placement de l'objet, les
  nouvelles particules naissent là où est l'objet et les anciennes continuent leur vie là où elles sont nées (une traînée
  naturelle). Les forces et les collisions travaillent alors dans l'espace de la Compo, plus dans celui de l'objet.

### Plusieurs renderers sur un calque 3D : GroupGeometryLayerUser (R15, 23/11/2026)

SMODE dessine un calque 3D avec plusieurs renderers quand son `renderer` est un `GroupGeometryLayerUser` : son vecteur
`renderers` (affiché dans l'arbre de SMODE comme enfants du calque, par exemple « Diffuse » puis « Simple Points » sur un tore :
la surface plus ses sommets en points).

- **Un `GeometryLayer` créé par script n'a pas de rendu** (`layer.renderer` vaut None) : rien n'est dessiné, sans erreur. Lui en donner un (pour un maillage : `SurfaceGeometryRenderer`, `components.removeAt(1)` pour ne garder que le diffus) (01/12/2026).
- **Les canaux unis du PBR ont un alpha** : `Uniform3dColorizer.color` dans `albedo`, `metallic`, `roughness`, `normal`, `emissive`, `occlusion` a `.alpha` en plus de rouge / vert / bleu ; l'interface l'affiche en RRGGBBAA (01/12/2026).
- `renderers` accepte n'importe quel renderer de géométrie : `SurfaceGeometryRenderer`, `PBRSurfaceGeometryRenderer`, les
  renderers de points / lignes, une `ReferenceGeometryLayerUser` (un matériau d'une Material Bank), et même un autre groupe.
- Le groupe a ses propres `opacity`, `activation` et `label`, pas de `blendingMode` (chaque renderer intérieur garde le sien).
  Pour emballer un renderer existant : mettre un `clone()` de lui dans le groupe (un objet n'est jamais possédé deux fois),
  passer son opacité / son activation sur le groupe et remettre celles du clone à 1 / allumé, sinon elles se multiplient.
- Chaque renderer intérieur a son propre `label` (vide par défaut) : un script peut y marquer ses renderers pour les retrouver.
- Leurs réglages, atteints par le vecteur (`layer.renderer.renderers[i]`) : `ThickLinesGeometryRenderer.thickness`
  (`PositivePixels`), `SimplePointsGeometryRenderer.size` (`PositiveReal`), `TubeLinesGeometryRenderer.radius` et
  `BallPointsGeometryRenderer.ballsRadius` (`PositiveMeters`), `opacity` / `autoIlluminate` (`Percentage`) : un lien ou une
  Function Cue les vise comme n'importe quelle variable.
- Vérifié par script sur un calque gardé hors du projet (emballer, ajouter, changer le type de l'un, retirer, déballer) : le
  vecteur se comporte comme les autres (`append`, `insert`, `removeAt`).

### Ordre de dessin des calques 3D : les particules au-dessus des maillages (R15, 23/11/2026)

Dans une Compo 3D, les calques sont dessinés du bas de la liste vers le haut : le calque en haut de la liste est dessiné en
dernier. Le test de profondeur joue entre calques, mais les particules n'écrivent pas de profondeur. Un maillage placé au-dessus
du calque de particules dans la liste est donc dessiné après lui et le recouvre partout, même là où les particules sont devant
le maillage (un tore émetteur au-dessus de ses particules : les particules toujours derrière). Avec le calque de particules
au-dessus du maillage, la profondeur est juste (les particules devant le maillage se voient, celles derrière sont cachées).

- Règle : un calque de particules (et son calque de lignes Connect Points) va **au-dessus de tous les calques 3D opaques de sa
  Compo**. Un calque créé par script : `c.layers.insert(i, layer)` à la place du premier calque 3D, pas `append` (qui le met
  en bas).
- **Ne pas retirer puis refaire un calque de particules pour le déplacer.** Un calque né sur un objet 3D (référence partagée +
  `EmitParticlesGeometryModifier`), retiré par script 4 images après sa reconstruction puis refait 2 images plus tard, a fait
  planter SMODE (`ACCESS_VIOLATION`, `rip=0`, sur un fil de rendu, pendant que ses shaders venaient d'être compilés). Placer
  plutôt les calques au bon endroit à leur création (`insert`), et faire naître les nouveaux maillages sous les particules ;
  un calque déjà mal rangé se remonte à la main dans l'arbre de SMODE.

## Shaders ISF à plusieurs vidéos, états de banque, données en texture (R15, 05/11/2026)

Vérifié en construisant un datamosh temps réel : un `IsfFileTextureModifier` reçoit deux clips et leurs vidéos de vecteurs, à 60 FPS.

**Variables d'un modifier ISF**
- **Nom d'une entrée au `LABEL` en camelCase (R15, 01/12/2026)** : seule une majuscule est ajoutée au début (`sizeMin` se lit `SizeMin`,
  `fullChance` se lit `FullChance`). Un code qui cherche l'entrée par le nom du shader ne trouve rien et échoue en silence : comparer avec
  la première lettre en minuscule.
- **Un déclencheur envoyé de l'extérieur en `bool` (R15, 01/12/2026)** : pas besoin d'une entrée `event`. Un programme bascule une entrée
  `bool` (par un lien OSC) à chaque frappe ; le shader garde la valeur précédente dans un petit buffer `PERSISTENT` `FLOAT` et agit
  quand elle diffère.
- **Des morceaux qui s'empilent et restent animés sur une vidéo (R15, 01/12/2026)** : un buffer `PERSISTENT` `FLOAT` pleine taille garde,
  pour chaque pixel, les coordonnées source qu'il montre (pas sa couleur) ; les nouveaux rectangles écrivent par-dessus, et la dernière
  passe lit `inputImage` à cet endroit.
- `mod.dynamicVariables` donne les entrées ; le nom utile est `d.getFriendlyName()`, soit le `LABEL` du shader avec des majuscules aux mots
  (`Pulses Per Measure`). `{d.getFriendlyName(): d for d in mod.dynamicVariables}` donne un accès par nom.
- **Une entrée image est un `OwnedPointer(TextureGenerator)`** : `dv["Clip B"].set(video)` accepte un `VideoFileTextureGenerator` créé par script.
- **Brancher une vidéo ajoute une variable dynamique `Transport`** (`StandalonePlayableCueTransport`) à la liste. Pour sauvegarder et restaurer des réglages,
  filtrer par `getOilClassName()`, sinon `float(d.toString())` lève `ValueError`.
- Classes observées : `float` de 0 à 1 = `Percentage`, `float` à minimum 0 = `PositiveReal`, autre `float` = `Real`, `bool` = `Boolean`, `long` avec `LABELS` =
  `CustomEnumeration`, `event` = `IsfEvent` (`.trig()`).
- `Percentage` : `set(0.35)` mais `toString()` renvoie `35.000` (diviser par 100 à la relecture). `CustomEnumeration` : `set("Motion First")` par le texte du menu,
  `toString()` renvoie ce texte, `.enumerators` liste les `CustomEnumerator` (`label`, `value`).
- **Piloter un `Percentage` de shader depuis un `Parameter(Percentage)` exposé (24/11/2026)** : un `ParameterLinkTarget` sur la variable
  du shader avec un `FunctionLinkModifier(Percentage, Percentage)` dont les deux clés (position 0 et 1) portent les valeurs **comme
  `set()` les prend** (0..1, pas le x100 de `toString()`) : une valeur OSC de 0.8 sur le Parameter (clés 0 → 0, 1 → 1) relue 0.8 sur le
  shader aussitôt. Vider les cibles du Parameter laisse le shader à la dernière valeur écrite par le lien.
- Réinstaller le modifier (`removeAt` + nouvel objet) détruit ses liens : les refaire, quelques frames plus tard, le temps que les variables existent.
- **Taille de référence du projet (R15, 19/11/2026)** : une `Scene` (le Show compris) n'a pas de `rasterizer` (`AttributeError`). La taille se lit
  sur la Content Map : `project.pipeline.contentMaps[0].rasterizer.resolution` (ou `.rootArea.resolution`), `width` / `height` (1920 x 1080).
  Une `Compo` en résolution héritée (`preset` « inheritedResolution », lue 0 x 0) mise dans un `SharedElement(TextureGenerator)` n'a plus rien
  dont hériter : « Empty resolution ». Lui donner une taille : `res.preset.set(40)` (custom), `res.linked.set(False)`, `width` / `height`.
- **Shader écrit dans un dossier tout juste créé (R15, 19/11/2026)** : le modifier peut rester plusieurs secondes en `liveStatus` « Could not find file
  ...fs » sans aucune variable, alors que le fichier est sur le disque ; il finit par se charger seul. 5 frames ne suffisent pas : attendre que les
  `dynamicVariables` apparaissent (réessayer à chaque frame), déclencher `mod.file.reload.trig()` une fois après ~30 frames, abandonner après quelques secondes.
- **Entrée ajoutée à un shader en place (R15, 19/11/2026)** : réécrire le `.fs` avec une entrée de plus, puis `mod.file.reload.trig()` : la
  nouvelle entrée apparaît dans `dynamicVariables` (avec sa valeur `DEFAULT`) et les autres gardent leurs valeurs.
- `TIMEDELTA`, `FRAMEINDEX`, `IMG_SIZE`, passes multiples et `PERSISTENT` fonctionnent. Le moteur tourne plus vite que le clip (60 Hz contre 25 fps) : pour traiter
  chaque image du clip une seule fois, détecter le changement dans une passe plutôt que compter sur `FRAMEINDEX`.
- **Un `struct` GLSL dans un shader ISF ne passe pas (R15, 04/12/2026)** : le shader compile hors de SMODE, mais SMODE affiche à la place une image fixe de
  rectangles clairs emboîtés, indépendante de l'entrée, alors que `liveStatus` reste `success`. Remplacer la structure par des variables globales.
  Cette image est donc à lire comme une erreur de compilation. `file.path.set(...)` vers un fichier d'un autre nom recharge aussitôt, pratique pour isoler la ligne fautive.
- Passes intermédiaires sans `PERSISTENT`, `FLOAT`, de taille fixe (922 x 576) : fonctionnent. Les mêmes avec `PERSISTENT`, dans une chaîne qui doit être lue dans la
  même image (phase liée à `FRAMEINDEX`), donnaient des couleurs fausses : ne mettre `PERSISTENT` que pour la mémoire d'une image à l'autre.
- Un grand buffer `PERSISTENT` de 3840 x 2160 servant de mosaïque (36 images de 640 x 360 écrites à tour de rôle, relues par recopie du buffer sur lui-même) fonctionne :
  trois à la suite plus un shader à quatre passes, projet resté à 60 FPS (RTX 4090 portable).
- **Shader ISF comme générateur (R15, 04/12/2026)** : `Oil.createObject("IsfFileTextureGenerator")`, `gen.file.path.set(...)`, posé dans `TextureLayer.generator`.
  Sa résolution héritée prend celle de la compo ; ses entrées sont dans `gen.dynamicVariables`, comme pour le modifier (apparaissent quelques frames après),
  et se pilotent par lien OSC. Sans entrée `inputImage` ; `TIMEDELTA` et un buffer `PERSISTENT` `FLOAT` de 1 x 1 donnent un défilement qui ne saute pas quand la vitesse change.
- **Une écriture différée sur un générateur cloné peut planter SMODE (R15, 04/12/2026)** : un script gardait un `IsfFileTextureGenerator` neuf dans une fermeture, pour écrire
  ses entrées quelques frames après ; entre-temps son contenu était cloné dans un `SharedElement` et l'original remplacé. Violation d'accès dans `Python.dll`
  (cause déduite de la chronologie, non isolée ; plus de plantage après correction). Ne garder aucun objet Oil d'une frame à l'autre : le retrouver par son élément à chaque fois.

**Une texture de données doit avoir un gamma de 1**
- Une vidéo qui contient des données (vecteurs, masques codés) est décodée comme une image : le 128 neutre devient environ 0,22 et le shader voit un déplacement
  parasite (37 px par image sur une plage de +-64 px), sans aucune erreur. Régler `video.gammaValue.enabled.set(True)` puis `video.gammaValue.value.set(1.0)`.
- Pour stocker ces données sans perte, `qtrle` (`.mov`, sans perte, un pixel par bloc de 16 px) a fonctionné.

**Avertissements de SMODE sur les vidéos** : il prévient sur une source MP4, sur un HAP dont le nombre de chunks est inférieur à threads / 4 (`-chunks 8` dans ffmpeg pour 32 threads),
et sur un codec hors de sa liste (HAP, HAP Alpha, Hap Q, HapR, ProRes, NotchLC). `qtrle` déclenche ce dernier avertissement, sans gêne observée.

**Vidéos synchronisées** : `reset.trig()` sur tous les `video.transport` puis `play.trig()` sur tous, dans la même exécution : 4 flux à 0 image d'écart par paire. Un
`video.transport.player = Oil.createObject("StandalonePlayer")` puis `player.parameters.looping.set(True)` est nécessaire pour une vidéo créée par script.
Un `StandalonePlayer` créé par script a `parameters.launchMode` en **manual** (affiché en bleu dans SMODE) : la vidéo peut
rester immobile (`ready`) et ce qui la lit saccade jusqu'à une relance à la main. Mettre
`player.parameters.launchMode.set(1)` (`restartWithActivation`, comme un player créé dans l'interface) : il démarre seul.

**États d'une `ParameterBank`** (`ParametersState`, testés sur `Boolean`, `Percentage`, `Real`, `PositiveReal`, `CustomEnumeration`)
- `state.apply.trig()`, `bank.applyNext.trig()` et `bank.currentStateIndex.set(i)` appliquent un état et pilotent les cibles liées. L'exemple officiel est
  `packs/Features/Misc/Parameters States.compo`.
- `bank.saveAsNew.trig()` capture toutes les valeurs de la banque, mais il faut laisser des frames avant de lire le nouvel état dans `bank.states` : 2 frames ont suffi.
- **Construire les états avant de poser les liens** : la capture ne touche alors pas aux cibles. Poser ensuite un lien n'envoie rien tant que la valeur du `Parameter` ne change pas.
- **Un lien n'envoie que les changements** : écrire directement dans la cible n'est pas écrasé (constaté sur 1 s, et différent du cas d'une variable de script, voir la section Scripts), mais réappliquer un
  état dont la valeur égale déjà celle du `Parameter` ne rétablit rien. Écrire aussi dans `p.value`, ou déclencher `p.applyNow.trig()` (testé : la valeur repart vers la cible).
- **Piège : ne jamais lier un `Parameter` à un menu (`CustomEnumeration`) d'un shader (corrigé le 12/11/2026).** Un `Parameter(CustomEnumeration)` sans choix vide le
  menu de sa cible. Remplir `p.value.enumerators` (`c = Oil.createObject("CustomEnumerator")`, `c.label.set(...)`, `c.value.set(...)`, pas de `clone`) ne tient pas :
  **SMODE n'enregistre pas ces choix dans la compo, seulement la valeur texte.** À la réouverture, la banque a un menu vide et son lien vide celui du shader.
  Un `Parameter(Integer)` ou `(Real)` lié vide aussi le menu dès le premier changement de valeur. Une fois le menu vide, l'entrée affiche toujours son texte
  (`toString()` renvoie « Tempo ») mais le shader reçoit 0, sans aucune erreur. Seule la recréation du modifier rend le menu. Contournement validé : un
  `Parameter(Integer)` non lié, dont un Script recopie la position dans le menu par son texte (`d.set("Tempo")`), en ne relisant la banque qu'une fois par seconde.
- Une banque survit à la recréation du modifier cible, états compris : il suffit de vider `p.targets` et de refaire les liens.
- Le déclenchement d'un état depuis une timeline n'a pas été testé.
- **Menus rappelés par un état sans les lier** : `Parameter(Integer)` non liés qui gardent la position du menu (Image Clip, Motion Clip...)
  et sélecteurs `Parameter(CustomEnumeration)` non liés (clip, vecteurs) qu'un Script applique quand ils changent. Quand deux sélecteurs
  dépendent l'un de l'autre (charger un clip écrit ses propres vecteurs dans le sélecteur de vecteurs), lire d'abord toutes les valeurs,
  puis appliquer : sinon la valeur de l'état est écrasée avant d'être lue. Réécrire dans la banque ce que l'utilisateur change ailleurs
  (fenêtre, raccourci de coupe), sinon réappliquer un état qui contient l'ancienne position ne fait rien.

**Tempo, audio, mesures**
- `TempoTool` (dans `compo.tools`) : `tempo`, `tap`, `resync`, `positionInMeasure`. Un `Link` (`ParameterLinkSource.target` = `positionInMeasure`) vers une entrée `Percentage` donne au shader
  sa position dans la mesure.
- Autres propriétés du `TempoTool` : `beatsPerMeasure` (longueur de la mesure, donc de `positionInMeasure`), `speedMultiplier`, `beatDuration` (ms), `positionInBeat`,
  `beatCount`, `tapCount`, `timeValue`. `positionInMeasure.toString()` renvoie un pourcentage (`34.667`).
- **Un tempo pour plusieurs effets (vérifié)** : un `TempoTool` créé par script dans les outils du Show
  (`masterScene.tools`, atteinte depuis un Script en remontant jusqu'à la `Scene` la plus haute), retrouvé par son label par
  chaque Script, son `positionInMeasure` lié au shader de chaque effet : un `tap`, un `tempo` ou un `resync` venu de n'importe
  lequel les fait tous bouger, en phase. Refaire le `Link` d'un effet quand il passe sur un autre `TempoTool`.
- `TempoTool.tempo.get()` donne le BPM (float), `tempo.set(128.0)` le règle, `resync.trig()` pose le premier temps maintenant
  (vérifié R15, 28/11/2026 : un Script y écrit toutes les 10 images un BPM mesuré hors de SMODE, d'autres Scripts le lisent).
- Depuis un Script dans les outils du **Project** (pas dans une Scene) : remonter par `parentElement` arrive à `Project`, et
  `project.masterScene` est le Show (`Scene`) ; ses `.tools` sont les outils du Show (vérifié R15, 28/11/2026). Une remontée
  qui cherche la plus haute `Scene` ne trouve rien de là.
- `AudioSpectrumLinkSource` : `extractor.audioChannel`, `extractor.frequencyInterval`, `extractor.amplitudeInterval`, `method`, pour envoyer une bande (kick) vers un paramètre. Câblage vérifié, pas le résultat sur du vrai son.
- `engine.status.gpuConsumption`, `.cpuConsumption`, `.frame.rate.toString()` (`16.67 ms / 60`) lisent la charge par script. La mesure GPU est bruitée, avec des pics isolés.
- `engine.status.frame` (`FrameInformation`, pas de `get()` dessus : lire ses champs) : `rate.get()` = images par seconde, `rate.toString()` =
  `"28.95 ms / 34.55"` (durée mesurée d'une image / cadence), `deltaTime` (s d'une image), `number`, `time`, `synchronous`.
  `engine.status.systemRamUsage` (octets), `.currentProjectPath`, `.onAir`, `.powerSaveMode`. `engine.status.graphicsProperties`
  (`GraphicsContextProperties`, pas de `get()`) : `cardName.get()` (`"NVIDIA GeForce RTX 4090 Laptop GPU (1)"`), `renderName`, `vendorName`,
  `videoRamUsage` (octets ; `.toString()` = `"2.6 / 16.0 GB"` utilisée / totale), `sharedRamUsage`, `vramSwapCount`, `vramErrorCount`,
  `graphicsCards` (vecteur). Utilisé par le pied de page du Node Editor (16/11/2026).

**Interface web d'un Script** (complète la section dédiée)
- Modifier `sourceCode` ou la version redémarre le serveur : une page ouverte rate une requête. Ne pas laisser une erreur réseau affichée à vie : l'effacer après quelques secondes, et recharger la page
  quand la version renvoyée par l'API change.
- `ThreadingHTTPServer` et sa file d'attente par défaut : 0 échec à 6 et 20 requêtes en parallèle, 49 refus sur 600 à 60 en parallèle.
- Un favicon en `data:image/svg+xml` dans le `<head>` s'affiche sans route supplémentaire ; vérifier à 16 px.
- **Curseurs** : un glissement envoie environ 60 valeurs par seconde, et un aller-retour vers le Script prend environ 90 ms. Tout envoyer met SMODE 0,33 s en retard
  sur la main. Une seule requête en vol par paramètre, avec la dernière valeur en attente derrière, ramène ce retard à 0,08-0,20 s. Envoyer toutes les 50 ms sans
  attendre la réponse a été pire (jusqu'à 0,44 s). Mettre à jour l'affichage du champ localement, pas au sondage suivant.
- Valeurs par défaut d'un shader ISF pour une interface : lire l'en-tête JSON (`/* ... */`). Le nom affiché par SMODE est le `LABEL` avec une majuscule à chaque mot
  (« Pulses per Measure » devient « Pulses Per Measure », « (s) » reste tel quel).

**Standard Pack** : `packs/Standard Pack/ISF/Stylize/Glitch/` contient `FastMosh` et `Feedback Mosh` ; `ISF/Color/Masking/Optical Flow Generator` et `ISF/Distort/Distortion/Optical Flow Distort` existent aussi.

## Un Script « plugin » : globals partagés, document, vidéos partagées (R15, 12/11/2026)

Vérifié en faisant d'un Script un plugin qu'on glisse seul dans n'importe quelle compo (datamosh temps réel).

**Scripts et documents**
- **Tous les Scripts partagent les mêmes globals Python, même d'un document à l'autre** (vérifié : une variable posée par un Script est lue par un
  autre). Deux exemplaires du même Script, ou deux versions, s'écrasent leurs fonctions et leur état. Parade : exécuter le code dans un
  dictionnaire à part par version (`exec(compile(code, ...), espace)`, en y passant `Oil` et `engine`) et garder un état par outil.
- Les wrappers Oil sont stables : `script` est le même objet Python d'une image à l'autre, donc `id(tool)` et `is` identifient un Script.
  **Mais seulement tant qu'il tourne (17/11/2026)** : quand le Script redémarre (même code reposé, Script rechargé), `script` peut être un
  nouvel objet Python : un état gardé par `id(tool)` est alors recréé et l'ancien reste en mémoire, plus jamais appelé. Vu avec un serveur
  HTTP lancé par le Script : l'ancien état tenait encore son port, le nouveau a reçu `WinError 10048` (port occupé). Remède : libérer le
  port d'un état qui ne tourne plus, et **réessayer le bind** chaque seconde au lieu d'une fois (un état arrêté depuis quelques secondes
  ne se distingue pas d'un état vivant).
  **Cela arrive aussi sans changement de code (22/11/2026)** : un Script lancé depuis des heures a reçu un nouvel objet `script` pendant
  qu'on éditait le projet ; l'ancien wrapper, gardé dans l'état arrêté, renvoyait ensuite une autre classe (`EnumerationDefaultWidget`) :
  il ne désigne plus du tout le Script. Un bind tenté une seule fois laissait la page parler à l'état arrêté (valeurs figées, requêtes
  en file jamais appliquées). Ne jamais utiliser le `tool` d'un état qui ne tourne plus.
  `tool.getUniqueIdentifier()` sur un `PythonScriptTool` lève `TypeError` (`juce::Uuid` non convertible).
- **Identifier un élément d'une session à l'autre (17/11/2026)** : `getUniqueIdentifier()` lève la même `TypeError` (`juce::Uuid`) sur
  tous les Element essayés (`Scene`, `TextureLayer`, `SharedElement(TextureGenerator)`, `PythonScriptTool`), et un élément n'a aucun
  champ texte libre où écrire une étiquette (variables d'un `TextureLayer` : `label`, `colorLabel`, `liveStatus`, `loading`, `activation`,
  `solo`, `editable`, `preset`, `frameProfile*`, `tools`, `worldMatrix`, `generator`, `renderer` ; un `SharedElement` a `runOnServer`,
  `expose`, `content` à la place des derniers). Ce qui marche en mémoire : `Oil.createObject("OwnedVector(WeakPointer(Element))")`,
  `append(Oil.createObject("WeakPointer(Element)"))`, `v[k].set(obj)` : accepte calques, Shared Elements, Scripts et modifiers de
  texture (`IsfFileTextureModifier`, `BlurV8TextureModifier`), `v[k].get() is obj` est vrai. Déclarée comme paramètre d'un Script, une
  telle liste est enregistrée avec le projet : **vérifié après sauvegarde + réouverture** (17/11/2026) pour un `SharedElement`, un
  `TextureLayer` et un `BlurV8TextureModifier` rangé 9 niveaux plus bas (chaque pointeur désigne l'élément vivant du projet rouvert,
  ses parents jusqu'au Show). Le moyen de retrouver les mêmes éléments après un redémarrage, même renommés ou déplacés (la liste
  n'existe qu'une fois le projet sauvegardé). Retirer le Script d'un tel test : `project.tools.removeAt(i)`.
- **L'adresse d'un objet, lisible par un pointeur (17/11/2026)** : `str()` d'un `WeakPointer` / `directPointer` donne l'adresse de la
  cible `@space/<uuid>` (ex. `str(ref.referencer.address.directPointer)` sur un `ReferenceGeometryLayerUser`) : stable et unique, la clé
  pour reconnaître un objet référencé. Seulement pour un objet du document : le pointeur d'un objet détaché affiche `""` (et
  `WeakPointer.set(None)` est refusé).
- **`is` peut mentir sur un objet refait (17/11/2026)** : l'enveloppe Python d'un objet Oil détruit, gardée dans un dictionnaire, peut
  être rendue pour un nouvel objet créé au même endroit (calques retirés puis reconstruits dans le même groupe) : `nouveau is ancien`
  est alors vrai. Un registre `{id: objet}` comparé avec `is` a donné aux nouvelles pièces les ids des anciennes. Oublier les entrées
  de ce qu'on détruit, ou comparer des adresses (point précédent).
- **SMODE n'exécute que les Scripts du document au premier plan** : un pont resté dans une compo en arrière-plan ne répond plus (504).
- Un Script glissé dans les outils démarre en `launchMode` `manual`. Après `sourceCode.set`, ses `dynamicVariables` ne sont remplies qu'au retour
  de l'appel (un `KeyError` sur leur nom dans le même appel).
- **Le code d'un Script est enregistré dans la compo**, pas relu depuis le `.py` : le mettre à jour en reglissant le fichier ou par
  `tool.script.sourceCode.set(texte)` (le Script repart sur le nouveau code). Tant que le document n'est pas enregistré, la mise à jour
  n'existe qu'en mémoire : après un plantage, la compo rouverte a l'ancien code.
- **Chemin du document** : remonter depuis le Script (`tool.parentElement`, puis `.parent` pour une Compo ou un pointeur) jusqu'à l'objet de classe
  `Document(TextureGenerator)`. `doc.nativeFile.toString()` donne le chemin absolu (`...\test datamosh2\test datamosh2.compo`), une chaîne vide tant
  qu'il n'a jamais été enregistré ; `doc.hasUnsavedChanges` ; son parent est le vecteur `Unsaved Documents` ou `Files`.
  Dans un projet, la remontée est Script → `Compo` → `TextureLayer` → `Scene` → `Project` → `OwnedPointer(Project)` →
  `ProjectDocument`, dont `nativeFile.toString()` est le chemin du `.project` (`Project` lui-même n'a pas de `nativeFile`).
- **Un objet supprimé ou d'un document fermé** : y accéder lève parfois `RuntimeError('Access violation - no RTTI data!')`, mais relire à chaque
  image un `Parameter` qu'on vient de retirer de sa banque a fait planter SMODE (pas d'exception Python). Ne jamais garder en cache un objet Oil
  sans vérifier qu'il existe encore (ici : relire la banque dès que son nombre de paramètres change).
- **Les objets qu'un autre Script garde (R15, 23/11/2026)** : SMODE partage les globals de tous les Scripts, un Script peut donc atteindre
  les objets Oil qu'un autre garde dans ses tables (un cache d'éléments par id...). Les y lire a fait planter SMODE : une telle table garde
  des objets dont l'élément a été retiré ou déplacé depuis. Pour regarder le projet de l'extérieur, le reparcourir depuis `script.project`
  (variables, vecteurs, pointeurs possédés : environ 17 000 visités en un appel sans souci), jamais le cache d'un autre Script.
- Les sauvegardes automatiques `<doc>.versions\<doc>.compo.AutoSave<date>` sont des compos complètes : copiées en `.compo` à côté de l'original,
  elles se rouvrent. Les états d'une banque y sont lisibles (`values` : clé = uuid du `Parameter`, valeur typée `'Real @... 2.`).

**Vidéos partagées par script**
- Élément partagé : `se = Oil.createObject("SharedElement(TextureGenerator)")`, `se.content = video`, puis `souscompo.tools.append(se)`.
  Son nom affiché est celui du fichier. Référence : `Oil.createObject("ReferenceTextureGenerator")`, `referencer.address.location.set(0)`
  (`internalIndirect`), `referencer.address.elementPointer.set(se.getVariableByName("content"))`, `referencer.shared.set(True)`.
- La vidéo derrière une référence : `ref.referencer.address.target.get()`. Rebrancher une référence sur un autre élément : refaire
  `elementPointer.set(...)`. `ref.clone()` donne une copie dont la cible est vide tant qu'elle n'est pas rebranchée.
- **Remplacer le contenu d'un `SharedElement` (R15, 19/11/2026)** : `se.content = autre` (par ex. une `Compo` qui contient une copie
  de l'ancienne vidéo : `layer.generator = se.content.clone()` d'abord, l'original appartenant au `SharedElement`). Toute référence
  dont l'`elementPointer` est `se.getVariableByName("content")` montre aussitôt le nouveau contenu, rien à rebrancher. La vidéo
  copiée démarre à l'arrêt : relancer `transport.reset` / `transport.play`.
- **Une vidéo partagée que rien ne référence ne joue pas** (sa position reste à 0, aucune charge mesurée) : une bibliothèque de clips partagés ne
  coûte que les clips branchés. Deux références au même élément partagent un seul décodage et un seul transport.
  Nuance (R15, 20/11/2026) : une vidéo partagée dotée d'un `StandalonePlayer` à qui on a dit `play` avance même si rien ne la
  référence : sa position ne prouve pas que quelque chose l'affiche (vérifier à l'écran).
- **Ce que contient un Shared Element des `tools` d'une Compo est hors de l'arbre des calques (R15, 23/11/2026)** : un parcours du projet par
  `layers` et le `generator` de chaque calque (une `Compo`) n'atteint jamais les Scripts et calques de `tools[i].content` d'un
  `SharedElement(...)`. Une Compo gardée comme élément partagé dans les tools d'une autre (une bibliothèque de clips, une compo branchée
  sur l'entrée d'un plugin) sort ainsi ses Scripts d'un tel parcours : descendre aussi dans le `content` de tout outil dont la classe
  commence par `SharedElement`.
- **Une vidéo créée par script n'a pas de lecteur (R15, 20/11/2026)** : `VideoFileTextureGenerator.transport.player` vaut `None`,
  `transport.play.trig()` met `state` à `playing` mais la position reste à `0:00:00:00`. Lui en donner un :
  `video.transport.player = Oil.createObject("StandalonePlayer")` (`parameters.looping`, `parameters.launchMode`) ; ensuite
  l'état est `ready` jusqu'à un nouveau `transport.play.trig()`.
- **Un élément partagé peut contenir une référence vers un autre : une « sortie » stable (R15, 20/11/2026)**. `sortie =
  SharedElement(TextureGenerator)` dont le `content` est une `ReferenceTextureGenerator` vers un élément `src` de la
  bibliothèque ; un calque ailleurs référence `sortie` : il montre `src` (vérifié à l'écran). Rebrancher seulement la
  référence intérieure (`sortie.content.referencer.address.elementPointer.set(autre.getVariableByName("content"))`) bascule,
  dès l'image suivante, chaque calque qui référence `sortie`, sans y toucher. Un élément fixe qui suit ce qu'un script choisit
  (le slot d'un lecteur, un deck), utilisable à la main de n'importe où dans le projet.
- Une entrée image d'un modifier ISF accepte une référence ; le code qui lisait `entrée.file` ou `entrée.transport` doit passer par `target`.
- `ref.referencer.address.target.get()` renvoie le même objet Python que `sharedElement.content` (`is` marche) : on sait quel élément de
  la bibliothèque une référence montre, quelle que soit sa classe (vidéo, `Compo`, `VideoInputTextureGenerator`).
- **Une entrée image sans image rend tout le modifier ISF noir (R15, 13/11/2026).** Un `VideoInputTextureGenerator` sans signal
  (`sourceResolution` `0x0` : carte de capture débranchée, source NDI injoignable), ou une vidéo vide, branché sur N'IMPORTE QUELLE entrée
  image, même une que le shader ne lit jamais : la sortie est entièrement noire, vues de debug comprises (un `vec4(..., 0.5, 1)` constant
  sortait noir), avec un `liveStatus` success. Ni un événement ni la recréation du modifier n'y font rien tant que l'entrée reste vide.
  Vérification : passer le `UniformTextureGenerator` du calque en rouge ; rouge avec le modifier actif = modifier sauté, noir = il tourne
  et sort du noir (le cas ici). Remède : ne jamais brancher en direct une source qui peut perdre son image ; contrôler le
  `sourceResolution` de la cible de chaque entrée.
- **Ce qui est branché juste après `mod.file.reload.trig()` est perdu (R15, 30/12/2026).** La relecture n'est pas immédiate : des
  entrées écrites quelques images après sont revenues au défaut du shader (un simple `UniformTextureGenerator` dans chaque entrée
  image, sans erreur). Relire d'abord, attendre (20 images ont suffi), puis reprendre les `dynamicVariables` et les écrire. Une entrée
  image où rien n'a été écrit contient ce `UniformTextureGenerator` : il n'a pas d'attribut `file`, et il donne bien une image
  (contrairement à une vidéo vide). Une entrée sans source se laisse donc à son défaut, sans y mettre de vidéo vide.
- Une webcam n'apparaît dans `engine.devices.devices` (classe contenant `VideoInput`) qu'une fois déclarée comme entrée vidéo dans
  SMODE, même si Windows la voit.
- **Une `Compo` créée par script et branchée directement sur une entrée image ISF (`OwnedPointer`) ne dessinait rien** (noir, alors que
  la même structure marchait ailleurs). Via un `SharedElement(TextureGenerator)` qui la contient et une `ReferenceTextureGenerator`, elle
  joue. Une compo a toujours une image (transparente sans contenu) : mettre une entrée vidéo dans une compo partagée garde le shader en
  vie quand le signal tombe.
- Un élément glissé à la main dans une compo bibliothèque est un `SharedElement(TextureGenerator)` dont le `content` peut être n'importe
  quel générateur de texture (`Compo`, `VideoInputTextureGenerator`...). Une `Compo` sans nom s'affiche `Compo Compo`
  (`getFriendlyName()`), son label est vide.
- **Le fichier d'une vidéo partagée (R15, 19/11/2026)** : `str(se.content.file.path.get())` quand le `content` est un
  `VideoFileTextureGenerator` (une `Compo` n'a pas de `file` : `AttributeError`, à entourer d'un try). Le label du
  `SharedElement` est souvent vide (nom affiché = celui du fichier). Le chemin revient sous la forme stockée, par exemple
  relatif au dossier du projet (`"Media/clip.mov"`) : voir « Un chemin peut aussi revenir SANS le nom du Media Directory ».
- **Trois labels pour une texture partagée (R15, 20/11/2026)** : le `SharedElement`, son `content` (une `Compo` par exemple) et
  chaque calque dont le `ReferenceTextureGenerator` pointe dessus ont chacun leur `label`. En renommer un ne renomme jamais les
  autres : un outil qui renomme le calque qui référence et la `Compo` laisse au `SharedElement` le nom qu'il avait à sa création.
  Pour afficher le nom d'un clip partagé, lire `se.content.label` d'abord et `se.label` à défaut, ou renommer aussi le `SharedElement`.
- **Les modifiers d'une texture partagée (R15, 19/11/2026)** : un modifier ajouté dans l'interface de Smode sur un
  `SharedElement(TextureGenerator)` va dans `se.content.modifiers` (le vecteur de modifiers du générateur qu'il contient : vidéo,
  image, `Compo`). Il agit d'un coup sur chaque `ReferenceTextureGenerator` qui pointe vers lui. Un modifier sur une référence
  (`layer.generator.modifiers` du calque qui référence) n'agit que sur cette place. Lecture / `append` / `removeAt` sur
  `se.content.modifiers` marchent comme sur le générateur d'un calque.
- **Un `SharedElement` peut vivre dans les `tools` de n'importe quelle Compo, imbriquée n'importe où (R15, 19/11/2026)**, pas
  seulement dans ceux du Show : un `ReferenceTextureGenerator` ailleurs dans le projet (une autre Compo, une entrée image d'un ISF)
  joue toujours son contenu. Les calques qui le référencent dans cette Compo peuvent être éteints (`activation` inactive) : le
  contenu partagé continue de jouer pour les autres références. Un calque dont la Compo n'a que des `tools` (aucun calque) ne
  dessine rien (transparent) : une Compo bibliothèque peut rester active.
- L'objet `Project` (`script.project`) n'a ni `filePath`, ni `path`, ni `file` : son chemin sur disque ne se lit pas par là.

**Entrées vidéo (R15, 12-13/11/2026)**
- `VideoInputTextureGenerator` : `device` (`VideoInputDeviceSelector` : `deviceName`, une `String` du type `Video Input 1` ; `address`,
  `factory`), `sourceResolution` (`PixelSize`, `0x0` sans signal), `keepLastImage`, `resolution`, `extractor` (`Parametric2dPlacement`).
  Choisir le périphérique par script : `gen.device.deviceName.set("Video Input %d" % canal)`.
- Périphériques : `engine.devices.devices`, classes `DirectShowVideoInputDevice` (carte de capture, webcam) et `NdiVideoInputDevice`
  (source NDI, `status` "error: The NDI Source ... is not reachable" quand l'émetteur s'arrête). Chacun a `ioChannel` (le N de
  `Video Input N`), `identifier`, `size` (`1280x720`), `status`, `initialized`. Une carte de capture rebranchée peut revenir sous un
  autre nom (`MiraBox Video Capture 6` puis `7`).
- Une entrée vidéo enregistrée avec la fabrique NDI se lit `device = {factory = "Remote Video Input"}` dans le `.compo`.
- **`deviceName` suffit, NDI compris (R15, 19/11/2026)** : un `VideoInputTextureGenerator` neuf à qui l'on donne
  `device.deviceName.set("Video Input 1")`, posé dans l'arbre, trouve le périphérique dont l'`ioChannel` vaut 1 et règle lui-même
  `factory` (`"Remote Video Input"` pour une source NDI) ; `sourceResolution` donne la taille de la source à l'image suivante. Un
  générateur neuf part avec `deviceName` `Video Input 1` et une `factory` vide.
- **Lire un périphérique (R15, 19/11/2026)** : `ioChannel.get()` marche (un entier), mais `identifier` est un `StringDeviceIdentifier`,
  `size` un `PixelSize` et `status` un `SuccessStatus`, aucun n'a de `get()` (`AttributeError`) : les lire par `toString()`
  (`getFriendlyName()` donne aussi l'identifiant). `engine.devices.devices` liste tous les périphériques (sorties vidéo, disques,
  audio) : garder les classes dont le nom contient `VideoInputDevice`.

**Lecteur vidéo et générateurs**
- `video.transport.player.parameters` : `in` et `out` (optionnels : `.enabled`, `.value`), `looping`, `speed`, `playMode`, `targetLength` ;
  `in` est un mot réservé Python : `getattr(params, "in")`. **Changer `file.path` garde le point `out` de l'ancien clip** : un clip plus court reste
  figé sur sa dernière image au lieu de boucler. Remettre `out.enabled` à False au chargement. Les temps s'affichent `h:mm:ss:images`.
- **Position de lecture (R15, 19/11/2026)** : `video.transport.position` est un `Seconds` ; `toString()` rend un timecode (`0:00:12:05`), `get()`
  rend des secondes en `float`. `float(position.toString())` lève donc `ValueError`. `player.parameters.speed` : `toString()` = `1`, `set(0.5)` marche
  (vitesse de lecture, réglable par script même sur un player détaché).
- `TempoTool.positionInBeat.toString()` est en pourcentage comme `positionInMeasure` (`57.847`) : diviser par 100.
- `UniformTextureGenerator` : générateur uni, presque gratuit, pour un calque dont l'image vient d'un modifier. Taille :
  `resolution.preset.set(40)` (Custom) puis `resolution.width.set(w)` / `height.set(h)`. Dans le shader, la taille de sortie se lit sur un tampon
  persistant (`IMG_SIZE(monTampon)`), l'image du calque n'étant plus la source.
- Avertissement d'une vidéo qtrle : « The codecs that are supported officially by smode are: HAP, HAP Alpha, Hap Q, HapR, ProRes, NotchLC and
  NotchLC Alpha. » (`liveStatus.success`), sans effet sur la lecture.

**Banques de paramètres (compléments)**
- Ajouter un `Parameter` à une banque existante est sans effet sur ses états : un état enregistré avant ne touche pas ce paramètre.
- Un `Parameter(CustomEnumeration)` **non lié** sert de sélecteur (liste de clips par exemple) : un Script remplit ses choix au chargement (ils ne
  sont pas enregistrés) et réagit au changement de sa valeur ; un état enregistré avec lui rappelle le choix.

**Outils de test sans toucher à l'utilisateur**
- Capture de la fenêtre SMODE en arrière-plan par `PrintWindow(hwnd, hdc, 2)` (voir « Vérifier visuellement ») : les rafales de captures avec
  la position du tempo ont permis de prouver qu'un gel s'enclenchait (images strictement identiques avec la vitesse à 0).
- Interface web : Edge headless avec `--remote-debugging-port` et `websocket-client` (`Runtime.evaluate`, `Input.dispatchMouseEvent`,
  `Page.captureScreenshot`, et `Runtime.exceptionThrown` pour attraper les erreurs JavaScript de la page).
- `EnumWindows` + `PrintWindow(hwnd, dc, 2)` sur chaque fenêtre visible du processus Smode capture l'éditeur (viewport) et la fenêtre de
  sortie ensemble, en arrière-plan. `msedge --headless=new --dump-dom --virtual-time-budget=3000 <url>` donne la page après l'exécution de
  ses scripts (menus remplis), sans CDP.
- L'utilisateur peut jouer en live pendant un test : relire l'état juste avant de le restaurer, et ne pas remettre des valeurs qu'il a changées.

**Coût d'un Script (R15, 13/11/2026)**
- Lire `{d.getFriendlyName(): d for d in mod.dynamicVariables}` coûte environ 0,3 ms (environ 35 variables) ; parcourir 15 éléments partagés
  d'une bibliothèque (`tool.content`, `file.path.get()`) 0,5 ms. Une fenêtre web qui demande son état 8 fois par seconde, chaque demande
  refaisant ces lectures, coûtait 5,7 ms par demande (moyenne du Script 1,2-1,5 ms par image). Remède : mémo par image, effacé à la fin
  de chaque image et juste après tout changement de structure (modifier recréé, élément ajouté), pour ne garder aucun objet Oil d'une
  image à l'autre ; et partie lente de l'état rafraîchie deux fois par seconde ou après une commande : retour à 0,4-0,6 ms.

**Retirer un élément partagé d'une bibliothèque, mettre ses fichiers à la corbeille (R15, 19/11/2026)**
- Un Script peut retirer un `SharedElement(TextureGenerator)` (vidéo partagée) de la Compo qui sert de bibliothèque avec
  `sub.tools.removeAt(i)`, en parcourant les indices à l'envers, sans plantage. Conditions respectées : plus aucune entrée de shader ne le
  référence (sinon l'entrée se retrouve vide, et une entrée image vide rend tout le shader ISF noir), et aucun objet Oil gardé d'une image
  à l'autre (mémo par image vidé juste après le retrait). Pour retrouver l'élément, `sub.tools[i] == tool` marche.
- Le lecteur de la vidéo lâche son fichier une fois l'élément retiré : environ 10 images plus tard, `SHFileOperationW` (`FO_DELETE`,
  `FOF_ALLOWUNDO | FOF_NOCONFIRMATION | FOF_SILENT | FOF_NOERRORUI | FOF_WANTNUKEWARNING`, par `ctypes`, dans un fil à part) met les fichiers
  à la corbeille sans erreur de fichier ouvert. `FOF_WANTNUKEWARNING` fait demander Windows quand un fichier est trop gros pour la
  corbeille, sinon il serait supprimé définitivement sans rien dire.
- Taille de la Compo qui contient un Script : `int(float(compo.rasterizer.resolution.width.toString()))` (même chose pour `height`).
- Un shader ISF lit ses entrées image en coordonnées normalisées (`IMG_NORM_PIXEL`) : une vidéo d'un autre format que la sortie (portrait
  dans du 1920 x 1080) est étirée. Le plus simple est de la cadrer avant, à l'encodage
  (`scale=W:H:force_original_aspect_ratio=decrease,pad=W:H:(ow-iw)/2:(oh-ih)/2:black,setsar=1` dans ffmpeg).

## Audio réactif

`AudioSpectrumLinkSource` — classe native pour injecter en continu l'intensité d'une bande de
fréquence dans n'importe quel paramètre via un Link.
- `.extractor` (`AudioSpectrumExtractor`) : `.audioChannel` (`WeakPointer(AudioDeviceChannel)`,
  `.set(channelObj)`), `.frequencyInterval`/`.amplitudeInterval` (`Interval` avec
  `.begin`/`.end`/`.center`/`.size`).
- **Unités changées en R15 (30/10/2026)** : `frequencyInterval` est un `Interval(Frequency)` en **Hz** et
  `amplitudeInterval` un `Interval(Decibel)` en **dB** (les deux étaient des `Percentage` en R13). Les
  anciennes valeurs en pourcentage sont bornées sans erreur (22.05 Hz minimum, 0 dB) -> intervalles de
  largeur nulle, la sortie reste à 0 et l'UI affiche les Links « Disconnected » alors qu'ils sont sains.
  Valeurs d'un extracteur neuf : 330-550 Hz, -40-0 dB. Fréquence : min 22.05 Hz, pas de max dur.
  Amplitude : bornée à [-50, 0] dB. `end >= begin` est imposé : régler `begin` au plancher, puis `end`,
  puis `begin`.
- Attributs R15 de `AudioSpectrumLinkSource` : `method` (`AudioSpectrumExtractorMethod` : 0 mean, 1 max,
  2 smoothMax — `mean` aplatit les bandes larges), `exponent`, `channel`, `outputChannel`, `outputValue`
  (sortie lisible, pratique pour déboguer). Paramètres exposés en unités naturelles :
  `Parameter(Frequency)`, `Parameter(Decibel)` (pas de types de déclaration `Oil.Frequency`/`Oil.Decibel` :
  utiliser `Oil.PositiveReal`/`Oil.Real` en tête de Script).
- Spectre d'un canal : `inputChannels[i].spectrum` (`AffineTransformedSampledRealFunction`,
  `inputScaling` = Hz par bin, ex. 43.15 = 44100/1024 ; `outputScaling` 50 / `outputOffset` -50 = 0..1
  -> -50..0 dB). Niveau : `channel.vuMeter.intensity.get()` (`PPMVuMeter`). Le device doit avoir
  `computeWaveformAndSpectrum` = True.
- Devices audio : `engine.devices.devices`, chaque `JuceAudioDevice` a `.inputChannels`
  (ex. "Left"/"Right" en DirectSound, 8 canaux nommés en ASIO Voicemeeter).
  Exemples : [smode-vizualiser](https://github.com/gyomh/smode-vizualiser),
  [smode-oscilloscope](https://github.com/gyomh/smode-oscilloscope).

## Scripts créés par programmation (PythonScriptTool)

**Moteur de script.** Python embarqué = CPython 3.12 complet (`python312.dll` + dossier `python\`, stdlib
entière : `http.server`, `socketserver`, `threading`, `json`), en R13 comme en R15, un seul interpréteur.
C'est la **seule famille de script** (aucun Lua ni JavaScript : l'analyse de `Plugins/*.dll` ne montre que
`Python.dll`, `PythonScriptTool`, `PythonEngineComponent`, `PythonFileScriptToolConverter` ; les autres
plugins « code » sont des intégrations tierces comme Notch, Substance, TouchDesigner). Conséquence : un
vérificateur de syntaxe externe en Python 3.11 rejette des f-strings imbriquées que Smode accepte (3.12).
`Oil` est déjà injecté dans le contexte d'un Script : `import Oil` est inutile. `site-packages/Smode/`
(`Oil.py`, `SmodeSDK.py`, `Sys.py`) enveloppe des extensions compilées dans `Smode.exe` : pas d'`import
Smode` depuis un interpréteur externe. La doc officielle (doc.smode.io, section Python scripting) précise que
l'API n'est pas publiée. Python 3.12.3 en R15 15.9 ; `sys.path` = `''`, `python\Lib`, `python\Lib\site-packages`,
`python\DLLs`, le dossier de Smode : pas de site-packages utilisateur, les paquets installés pour un autre Python ne
sont pas visibles. Le dossier de travail était `C:\WINDOWS\system32` (30/10/2026) : utilisez des chemins absolus.

Confirmé fiable :
```python
tool = Oil.createObject("PythonScriptTool")
tool.script.sourceCode.set(codeString)
tool.launchMode.set(4)   # atEveryUpdate
```
Debug : `.script.numExecutions.get()` (compteur, tourne ou pas), `.script.lastExecuteResult.
status.state/.message` (erreur), `.script.lastExecuteResult.printed` (stdout du dernier run).
`tool.script.parentElement` pointe vers son conteneur DIRECT, pas la scène racine — piège si on
suppose la même structure que le script du pont MCP lui-même.

**Paramètres déclarés (`nom: Oil.Type(...)`) — CORRIGÉ R15 (06/10/2026)** : l'ancienne version de
cette référence affirmait qu'ils n'étaient pas introspectables de l'extérieur (`.dynamicVariables`
vide). C'est faux **une fois le script compilé** (`tool.execute.trig()` après `sourceCode.set`) :
`tool.dynamicVariables` liste les paramètres **dans l'ordre de déclaration** et chacun est lisible
ET modifiable : `dv[i].get()`, `dv[i].set(v)`, `dv[i].getFriendlyName()` (libellé affiché), slots
`WeakPointer` (`dv[i].set(layer)`), vecteurs (`dv[0][k].set(layer)`), boutons Boolean (`.set(True)`).
Un câblage de slots par script est donc possible. Les valeurs et les liens (Parameter bank →
paramètre) **survivent à une recompilation** tant que le nom de la variable ne change pas ; renommer
une variable détruit l'ancien paramètre (nouvel objet, valeur par défaut).
- **Vu autrement après un remplacement de code (R15, 30/10/2026)** : `tool.script.sourceCode.set(nouveauSource)` sur un Script
  dont l'utilisateur avait changé les options (N Bands = 10) les a remises aux défauts écrits dans le nouveau source (64).
  Après avoir remplacé le code d'un Script qui a des réglages, les relire et les reposer par `dynamicVariables`, puis
  `execute.trig()`. **Revu (R15, 24/11/2026)** : un chargeur dont les réglages déclarés sont passés de 59 à 9 (mêmes noms
  gardés pour les 9), son texte remplacé par `sourceCode.set` : toutes les valeurs sont revenues à leur défaut, celles des
  réglages gardés comprises (un graphe JSON et ses liaisons, des `Oil.String`) : perdues. Avant de changer les réglages
  déclarés d'un Script en service, copier ses valeurs ailleurs et les reposer après.
- Libellé affiché = nom de variable : camelCase coupé en mots, **espace inséré avant un chiffre**
  (`bone3Rotation` → « Bone 3Rotation », `boneRotation3` → « Bone Rotation 3 », `BONE3Rotation` →
  inchangé). Impossible d'obtenir « Bone3 Rotation » ni un numéro dynamique côté Script ; le libellé
  d'un `Parameter` de bank, lui, est libre (`p.label = ...`).
- Types vus : `Oil.Boolean`, `Oil.Meters`, `Oil.PositiveMeters`, `Oil.PositiveInteger`, `Oil.String`,
  `Oil.createObject("Angle")`, `Oil.createObject("WeakPointer(Layer)")`,
  `Oil.createObject("OwnedVector(WeakPointer(Layer))")` (liste de slots dont le script règle la
  taille lui-même avec `append` / `removeAt`, ex. selon un entier « nombre de bones »).
- **Noms en MAJUSCULES conservés tels quels** (`RELOCATE` → « RELOCATE », `SECTION_RELOCATE` → inchangé,
  `x_RELOCATE` → « X_RELOCATE »). Astuce pour structurer le panneau : des faux paramètres
  `RELOCATE: Oil.String("--------")` servent de titres de section (remettre la valeur à chaque exécution si
  l'utilisateur la modifie : `setattr(script, "RELOCATE", "-" * 40)`).
- **Les déclarations de paramètres doivent précéder tout autre statement, `import` compris**
  (`ScriptStatementOrderException: Parameter declarations should be placed before any other
  statement`) : mettre `import math` etc. après le bloc de déclarations.
- **Noms réservés** : toute variable de script qui porte le nom d'un attribut natif d'élément (ex.
  `preset`, `label`, `tools`, `activation`) entre en conflit : `script.preset` renvoie le
  `ElementPresetSelector` natif, pas votre variable (`'ElementPresetSelector' object has no attribute
  'enumerators'`). Préfixer (`lightPreset`).
- Types de déclaration vérifiés : `Oil.HsvColor()`, `Oil.Percentage(x)`, `Oil.PositiveMeters(x)`,
  `Oil.Boolean(x)`, `Oil.PositiveInteger(x)`, `Oil.createObject("Angle")` ; `Oil.Angle` et
  `Oil.Color` n'existent pas. Angles en radians (`.set(math.radians(d))`).
- **Installer et lancer un Script depuis le pont** : `sourceCode.set(src)` + `parent.tools.append(t)`
  compile bien (`dynamicVariables` remplies) mais n'exécute pas ; faire `t.execute.trig()` dans un
  appel, puis lire `script.lastExecuteResult` / `numExecutions` dans l'appel **suivant** (l'exécution
  a lieu après le retour du pont). Pour changer un paramètre : `t.dynamicVariables[i].set(v)` puis
  `execute.trig()`. Un `print` du Script apparaît dans la sortie de l'appel qui a déclenché l'exécution.
- Un `Real` refuse un `int` Python (`TypeError ... expected Real or float`) : toujours `float(...)`.
- Un script peut aussi s'auto-câbler / se recolorer lui-même (`script.colorLabel`, `script.x.set(...)`).
- **Les scripts partagent le même espace de noms global (R15, 06/10/2026).** Deux copies du même script
  dans un projet (ex. un rig de bras et un rig de jambe) lisent et écrivent les **mêmes** `globals()` :
  un drapeau « initialisation à l'import faite » posé par le premier empêche le second de créer ses
  objets (banks de paramètres jamais créées), un cache d'étiquette partagé bloque la mise à jour du
  `label` du second, et tout état mémorisé d'une image à l'autre (pose précédente, etc.) est mélangé
  entre les deux. **Ne jamais stocker d'état par script dans `globals()` directement** : ranger l'état
  dans un registre indexé par l'objet qui distingue le script, par exemple sa compo :
  ```python
  def S():
      reg = globals().setdefault('_REGISTRY', [])
      comp = script.parentElement
      for c, d in reg:
          if c is comp: return d          # le même élément Smode donne toujours le même objet Python
      d = {}; reg.append((comp, d)); return d
  ```
- **Les globals partagées incluent aussi le pont MCP (09/10/2026)** : un Script Manual déclenché
  depuis le pont (`tool.execute.trig()`) s'est exécuté de façon synchrone dans l'appel du pont, et sa
  variable de boucle `t` (niveau module) a écrasé le `t` du pont (-> `'WidgetTool' object has no
  attribute 'launchMode'`). Mettre tout le corps d'un script dans une fonction
  (`def _monscript_main(): ...`, puis l'appeler) : rien ne fuit à part ce nom de fonction.
- **Un paramètre `CustomEnumeration` perd ses `enumerators` quand le script recompile**
  (`sourceCode.set(...)`), contrairement aux autres valeurs de paramètres : la remplir à nouveau à
  l'exécution suivante, et ne pas considérer une liste vide comme une « première installation » seulement.
- **Un `HsvColor` réglé sur un `Parameter` tout juste créé, avant son append dans la banque, ne tient pas**
  (retour à `00000000`), alors qu'un `Percentage` tient : copier les couleurs (`red/green/blue/alpha`)
  après l'append.
- **Un Script peut vivre dans un `Group3dLayer`** (`group.tools.append(tool)`) : `script.parentElement` est
  alors le groupe (`.layers`, `.tools`, `.placement`, `.worldMatrix`), pas la Compo. Chaîne de parents
  vérifiée : script → `Group3dLayer` → (groupes imbriqués…) → `Compo` → `TextureLayer` → `Scene` → `Project`
  (`element.parentElement`, `AttributeError` au sommet). `rasterizer`, `currentCamera` et `defaultCamera`
  n'existent que sur la **Compo** : la retrouver en remontant les parents jusqu'à `getOilClassName() ==
  'Compo'`. `Group3dLayer.tools` accepte `PythonScriptTool`, `ParameterBank` et `MaterialBank`. La
  `worldMatrix` d'un groupe **hérite des groupes parents** (rotation / position cumulées) : un rig dans un
  groupe lui-même dans un groupe tourné fonctionne si on travaille en coordonnées locales du groupe et si on
  lit la `worldMatrix` du groupe pour toute orientation monde (ex. poignée face à la caméra). Permet des rigs
  imbriqués (corps > bras, jambes) avec un script par groupe (voir état par script ci-dessus).
  Vérifié : `comp_a is comp_b` est vrai pour deux lectures du même élément, y compris après `gc.collect()`.
  (`getUniqueIdentifier()` lève une exception, `WeakPointer.toString()` renvoie une chaîne vide : pas
  utilisables comme identifiant.) Un script collé depuis un fichier Windows peut avoir des fins de ligne
  `\r\n` : sans effet sur l'exécution, mais `sourceCode.get() == fichier` est alors faux.

**Cascade d'activation** : un calque racine `activation="inactive"` gèle tout ce qui est dessous
(y compris des Scripts "At Every Update" imbriqués), sans erreur ni message. Réflexe de debug si
un script "ne tourne plus" : vérifier `layer.activation.get()` en remontant toute la hiérarchie,
pas seulement le script lui-même.

### Déclencher un Script depuis un autre Script (slots) — confirmé R15 (30/09/2026)

- Déclarer un slot où l'utilisateur glisse un Script : `slot1: Oil.createObject("WeakPointer(PythonScriptTool)")`.
  `script.slot1.get()` renvoie le `PythonScriptTool` (ou `None`).
- Exécuter ce Script : `tool.execute.trig()` (`execute` est un objet `Trigger`, pas une fonction :
  `tool.execute()` lève `'Trigger' object is not callable`). Synchrone, incrémente `numExecutions`.
- `Oil.createObject("Trigger")` est déclarable en paramètre de Script, mais aucune méthode de
  lecture (seulement `.trig()`) : pas de moyen trouvé de détecter un clic depuis le Script.
  Un `Oil.Boolean(False)` remis à `False` par le script fait office de bouton.
- `tool.getUniqueIdentifier()` **plante** : `TypeError: Unable to convert function return value
  ... juce::Uuid`. Ne pas l'utiliser. Une exception non rattrapée dans un Script "At Every
  Update" l'arrête complètement (le pont MCP répond alors en 504).
- Le namespace `globals()` d'un Script **survit au recollage du code** : une fonction retirée du
  source reste appelable jusqu'au redémarrage de Smode. Un serveur HTTP créé avec
  `if "x" not in globals()` garde aussi l'ancienne classe de handler. Solution du pont : case
  `restartServer` (purge des fonctions absentes du source via `ast` + `script.script.sourceCode.get()`,
  puis redémarrage du serveur dans un thread — `shutdown()` bloquerait le thread principal).

### Déplacer un Script dans les outils d'une autre Compo — confirmé R15 (19/11/2026)

- `copie = tool.clone()` sur un `PythonScriptTool`, puis `autreCompo.tools.append(copie)` et `tools.removeAt(i)` de l'original
  (depuis un autre Script, jamais depuis lui-même) : la copie garde son code et **tous ses paramètres**, y compris une liste
  `OwnedVector(WeakPointer(Element))` déclarée en paramètre (ses pointeurs restent valides). Elle repart comme un nouveau
  Script : `parentElement` est la nouvelle Compo, l'état Python gardé par l'original n'est pas repris.
- Un Script qui sert une page web garde son port tant que son état n'est pas arrêté : faire fermer le serveur de l'original
  (`shutdown()` + `server_close()`) **avant** de le retirer, sinon la copie prend le port suivant.
- Une Compo créée par script (`TextureLayer` + `Compo`, résolution en Custom) peut recevoir des calques et des outils dans la
  même exécution ; relire l'objet depuis son vecteur après `append` (`compo.layers[len(compo.layers) - 1].generator`).
- Une liste `OwnedVector(WeakPointer(Element))` d'un Script peut être remplie par un autre Script (vider avec `removeAt`, puis
  `append(Oil.createObject("WeakPointer(Element)"))` et `.set(SharedElement)`) : le Script propriétaire lit `vec[k].get()`.
  Une `ReferenceTextureGenerator` (entrée image d'un modifier ISF) peut pointer vers un `SharedElement` des outils du Show
  depuis une Compo imbriquée : `elementPointer.set(se.getVariableByName("content"))`.

### Recharger un script / vider le cache Python — confirmé R15 (06/10/2026)

- Smode R15 n'a **qu'un seul interpréteur Python embarqué** (`sys.prefix` = dossier `python` de Smode
  Compose), ~170 modules chargés au démarrage (stdlib, `Smode`, `Smode.Oil`, `_cppSmode*`). Un module
  utilisateur importé par un Script reste dans `sys.modules` : le modifier sur disque ne suffit pas, il
  faut le purger (modules utilisateur seulement, en épargnant `__main__`, `Smode*`, `_cpp*`, stdlib et
  site-packages) puis `importlib.invalidate_caches()`, et supprimer au besoin les `__pycache__`.
  L'API Oil n'expose aucun cache de scripts (`PythonScript` : `sourceCode`, `lastCompileResult`,
  `lastExecuteResult`, `numExecutions`, `verboseDebug`).
- **Smode ne garde pas le chemin du fichier source d'un Script**, seulement le texte collé
  (`sourceCode`). Pour recharger le code d'un Script depuis un `.py`, il faut apparier soi-même, par
  exemple par le titre de la boîte d'en-tête du fichier ou par `label` == nom du fichier (un Script qui
  renomme son label casse cet appariement), puis `tool.script.sourceCode.set(src)` (recompile).
- Les Scripts se trouvent dans les **`.tools`** de la Scène, de la Compo (le `generator` d'un
  `TextureLayer`) et des groupes, **pas dans `.layers`**. Dans un Script, `script` est le
  `PythonScriptTool` et `script.script` l'objet interne qui porte `sourceCode`. Pour se reconnaître
  soi-même parmi les tools : `tool is script` (`getUniqueIdentifier()` n'est pas convertible).
- Ne pas recharger le Script du pont (`smode_bridge`, « At Every Update ») depuis un autre Script : il
  faut le sauter explicitement.
- **Piège d'écriture de fichier sous Windows** : `open(chemin, "w")` convertit `\n` en `\r\n` ; pour écrire
  un `.py` sans altérer les fins de ligne, ouvrir en binaire ou avec `newline="\n"` (sinon
  `sourceCode.get() == fichier` est faux, voir plus haut).
- Exemple complet : dépôt [smode-clear-script-cache](https://github.com/gyomh/smode-clear-script-cache) (options `NAME_FILTER`,
  `CLEAR_PYCACHE`, `RELOAD`, `RELOAD_SCRIPTS`).

### Sous-processus et fils depuis un Script — confirmé R15 (01/10/2026)

- **Une boîte de fichier lancée par un sous-processus d'un Script s'ouvre derrière toutes les fenêtres** (R15, 01/01/2027) : les boutons
  semblent ne rien faire, et chaque clic ajoute une boîte cachée. Donner à la boîte une fenêtre propriétaire `TopMost` invisible et la
  mettre au premier plan en s'attachant au fil de la fenêtre active (`AttachThreadInput`, puis `SetForegroundWindow`) ; une seule boîte
  à la fois.

- **Ne jamais faire attendre le fil principal** un sous-processus qui interroge l'interface Smode
  (UI Automation) : pendant l'attente, Smode ne répond plus à UIA (`0 elements`, ou `FindAll`
  « Unrecognized error »). `subprocess.run` direct et fil séparé + `join()` échouent tous deux ;
  `Popen` non bloquant fonctionne. Constaté dans un script lancé par Execute et via le pont ; un autre
  script utilisant la même lecture avec `join` fonctionnait pourtant chez l'auteur : cause de la différence
  non élucidée, le motif non bloquant ci-dessous est donc le plus sûr.
- **Motif qui marche** : le Script lance un fil `daemon` et retourne aussitôt ; le fil fait son travail
  (sous-processus, réseau), puis fait exécuter le code Oil sur le fil principal en postant
  `{"code": ...}` sur un pont HTTP local tournant dans un Script « At Every Update » (voir "Le pont
  MCP"). Le fil lui-même ne touche jamais à Oil.
- **Retour d'info** : les paramètres d'un Script se règlent de l'extérieur via `tool.dynamicVariables`
  (voir « Paramètres déclarés », corrigé R15) ; `tool.label = "..."` reste le moyen le plus simple de
  rendre un état visible dans l'arbre (retrouver le `PythonScriptTool` en parcourant
  `layer.generator.tools`, par préfixe de label ; `getUniqueIdentifier()` est inutilisable). Un Script
  qui remet son propre `script.label` à chaque exécution garde le préfixe stable.
- `tool.script.numExecutions.get()` = 0 : l'Execute cliqué n'a pas atteint ce Script (mauvaise ligne,
  ancien script homonyme, ou script absent du projet rechargé sans sauvegarde).
- Créer un Script dans un projet : `t = Oil.createObject("PythonScriptTool")`, `t.script.sourceCode.set(src)`,
  `t.launchMode.set(0)`, `t.label = "Nom"`, `layer.generator.tools.append(t)` — confirmé.
- **« At Every Update » réexécute toute la source à chaque image, dans les mêmes globals** (R15, 18/10/2026) : chaque
  `class` est recréée à chaque image. Une classe d'exception levée par un fil et attrapée quelques images plus tard
  n'est plus le même objet : `except MonErreur:` la rate. Gardez ces classes (tout ce qui se compare par identité)
  dans un dictionnaire persistant : `MonErreur = _ETAT.setdefault("MonErreur", MonErreur)`.
- **Smode reconstruit le Script à partir de son texte à chaque exécution** (R15 15.9, 30/10/2026). Chaque exécution
  passe par `SmodeSDK.PythonScriptInstance` (`site-packages/Smode/SmodeSDK.py`) : `ast.parse` de toute la source,
  exécution des déclarations de paramètres (les paramètres sont recréés), `ast.unparse` des autres instructions,
  `compile`, puis `exec`. En « At Every Update », c'est à chaque image, quoi que fasse le code. Le coût suit le
  nombre de nœuds de syntaxe et de paramètres (~0,05 ms chacun) ; les commentaires et une chaîne littérale coûtent peu
  tant qu'ils restent courts, **mais le coût suit aussi leur longueur** (mesuré le 23/11/2026, parse + unparse + compile
  dans le Python de SMODE) : 300 Ko de code gardés dans une chaîne = **10,5 ms par image** (environ 4 fps sur un projet
  à 15-20 fps) ; 33 Ko de commentaires ≈ 0,2 ms ; un en-tête décoratif de 2 Ko ≈ 0,01 ms. La chaîne n'est donc une
  solution que pour un code modeste : au-delà, le fichier lu une fois (ci-dessous) ; un chargeur de quelques lignes
  avec 6 paramètres ≈ 0,4 ms. **Le code en clair (hors chaîne) coûte bien plus cher par Ko** : 72 Ko de fonctions = 82 à
  99 ms par image, 123 Ko = 62 ms, 17 Ko = 13 ms (contre ≈ 0,035 ms par Ko dans une chaîne) ; chaque paramètre déclaré
  ≈ 0,015 à 0,05 ms (un chargeur avec 70 paramètres ≈ 1,4 ms). Mesuré : Script vide 0,1 ms ; un pont HTTP de 250 lignes avec 10 paramètres 9,4 ms par
  image (environ 2 fps sur un projet à 12 fps) ; un Script de 4000 lignes faisait passer un projet de 11,8 à
  6,6 fps (7,2 fps avec son corps non exécuté).
  - Gardez le code dans une chaîne exécutée une seule fois, et n'appelez qu'une fonction à chaque image (0,6 ms pour
    le même pont avec 2 paramètres) :
    ```python
    port: Oil.PositiveInteger(8891)

    _MON_CODE = r'''
    def ma_frame():
        ...
    '''
    if globals().get("_MON_CODE_EXEC") != _MON_CODE:   # première exécution, ou nouveau code collé
        exec(compile(_MON_CODE, "mon_script", "exec"), globals())
        _MON_CODE_EXEC = _MON_CODE
    ma_frame()
    ```
  - Ou gardez le code dans un fichier lu une fois : `try: ma_frame()` / `except NameError: exec(open(chemin).read(),
    globals())`. Pour le relire quand le fichier change, le code vérifie `os.path.getmtime` toutes les quelques
    secondes et retire `ma_frame` de `globals()` : l'image suivante relit le fichier.
  - Tout ce qui est hors de la chaîne est réécrit et recompilé à chaque image : gardez cette partie et le nombre de
    paramètres aussi petits que possible.
  - Les fonctions créées par `exec(compile(src, "mon_script", "exec"))` ont `__code__.co_filename == "mon_script"` :
    une purge des fonctions périmées peut épargner les fonctions des autres Scripts dans les globals partagés.
- **Fils et verrou Python (GIL)** (R15, 18/10/2026, mesuré depuis un fil de Script pendant que Smode tourne) : Smode
  garde le verrou la plupart du temps. Chaque appel `ctypes` par `WinDLL` le rend, puis attend ~30-250 ms pour le
  reprendre : `time.sleep(0.02)` dure 49 ms (médiane), une capture d'écran 40x40 (10 appels GDI) 149 ms,
  `EnumWindows` + `GetWindowText` sur 430 fenêtres 619 ms, une ligne de journal (open / write / close) ~100 ms. Une
  attente active n'est pas meilleure.
  - Les appels rapides qui n'attendent jamais le fil principal de Smode peuvent garder le verrou : chargez la DLL
    avec `ctypes.PyDLL` (Windows 64 bits n'a qu'une convention d'appel). Capture 149 -> 41 ms, recherche de fenêtres
    619 ms -> 1 ms.
  - Jamais par `PyDLL` : ce qui envoie un message aux fenêtres de Smode (`GetWindowText` envoie `WM_GETTEXT` au fil
    principal : utilisez `InternalGetWindowText`, même résultat sans message), les appels bloquants (`MessageBox`),
    les entrées (`SendInput`, `SetCursorPos`), l'activation, le presse-papier.
  - Écrivez les fichiers depuis un seul fil dédié alimenté par une `queue.SimpleQueue` (le fil de travail n'attend
    plus).
  - Pas de hook bas niveau (`WH_KEYBOARD_LL` / `WH_MOUSE_LL`) en Python dans Smode : chaque événement d'entrée du
    système attend le callback Python (les touches envoyées par `SendInput` prenaient ~50 ms chacune). Placez le hook
    dans un processus séparé (par exemple PowerShell avec du C# par `Add-Type`) et renvoyez ses événements par stdout.
  - Un fil lancé depuis le pont MCP ne tourne que pendant que le fil principal exécute du Python, et les globals du
    pont sont réaffectées entre deux appels : importez dans la fonction du fil.
- Une ligne de commande Windows est limitée à 32767 caractères : un long script PowerShell passé par
  `-EncodedCommand` échoue avec *The filename or extension is too long*. Écrivez-le dans un fichier `.ps1`, lancez-le
  par `-File`, et lisez les commandes avec `[Console]::In.ReadLine()`.

### Lire la sélection de l'UI (UI Automation, hors Oil)

Oil n'expose aucune sélection (rien dans `engine`, `project`, scènes, timelines). Voir le projet
[smode-selection-reader](https://github.com/gyomh/smode-selection-reader) : lecture du titre du panneau Paramètres. Limites : un seul panneau
Paramètres non verrouillé ; l'arbre UIA est plat (≈780 enfants sous la fenêtre, ≈1500 éléments
`Custom` sans nom) donc **le nom d'une timeline sélectionnée est toujours « Main Timeline »**,
impossible de savoir de quelle scène/compo elle vient — sélectionner le layer de la scène/compo.
`FindAll` coûte ≈5 ms par élément même filtré par type : mettre en cache la position du titre,
`AutomationElement.FromPoint` (renvoie un `Custom` vide sur le titre) puis les voisins
`TreeWalker.RawViewWalker` (`GetNextSibling`/`GetPreviousSibling`) pour trouver le `Text` (≈1 s au lieu
de 4 s). `Add-Type -AssemblyName WindowsBase` requis pour `System.Windows.Point`.

Autres constats (R15, 30/09/2026) :
- **Le panneau verrouillé (épingle) n'affiche pas l'élément sélectionné** : lire un onglet verrouillé donne
  un succès trompeur. Tous les panneaux non verrouillés affichent la même sélection ; un seul onglet est lu à
  la fois (le contenu des onglets inactifs est absent de l'arbre UIA).
- Détection du verrou par les pixels de l'icône : abandonnée. Elle marchait sur l'écran principal mais, sur un
  écran secondaire (1920x1080, 100 %, fenêtre non plein écran, coordonnées négatives), les `BoundingRectangle`
  des enfants sont décalés d'environ 950 px en X (Y et bord gauche corrects) ; même avec
  `PerMonitorV2` le décalage reste (probable défaut JUCE multi-écrans / DPI). Ne pas se fier aux
  coordonnées UIA pour capturer l'écran.
- Le titre du panneau Paramètres est un `Text` de proportion largeur/hauteur ≈ 6,82 (300x44 ou 150x22), sans
  `:` final et sans `ComboBox` sur la même ligne : ce filtre écarte les valeurs numériques, le titre du
  Viewport et le panneau « Remaining: ».
- **Bouton Execute de la LIGNE d'un Script dans l'arbre Éléments : ne change pas la sélection** ; seul le
  bouton Execute du panneau Paramètres du Script oblige à sélectionner le Script (la sélection devient alors le
  Script lui-même).
- Lancé depuis Smode (processus GUI sans console), un `subprocess` doit recevoir `stdin=subprocess.DEVNULL`
  (avec `stdout=PIPE`, `stderr=PIPE`, `creationflags=0x08000000` pour masquer la fenêtre), sinon
  `OSError(9, 'The handle is invalid')` après un redémarrage de Smode (non reproductible via le pont, dont les
  handles sont valides). Sortie en UTF-8 côté PowerShell (`[Console]::OutputEncoding`) et décodage
  `utf-8-sig` côté Python pour les noms accentués.

### Déformer une géométrie par rig (Transform3d + masques) — confirmé R15 (07/10/2026)

- `GeometryLayer.generator.modifiers` (`OwnedVector`) reçoit des `…GeometryModifier` : trouvés par essai de
  `Oil.createObject` : `Transform3dGeometryModifier`, `ScaleGeometryModifier`, `DisplaceGeometryModifier` (pas de Bend /
  Twist / Skin natifs). Masques (`modifier.masks`) : `LinearGeometryMask`, `SphereGeometryMask`, `BoxGeometryMask`,
  `CylinderGeometryMask`, `NoiseGeometryMask`, `RandomGeometryMask`, `FunctionGeometryMask`.
- `Transform3dGeometryModifier` : `anchor` (x/y/z en mètres, repère local de la géométrie), `rotation` (`EulerAngles`,
  ordre 0 = Rz·Ry·Rx, radians), `translation`, `scale`, `intensity`, `masks`. Sans masque : poids 1 partout.
- `LinearGeometryMask.segment.begin / end` (`Segment3d`) : poids 0 au début, 1 à la fin et au-delà (rampe bornée) → zone de
  transition d'un pli. Plusieurs modifiers enchaînés (pivot = articulation courante, rotation relative au bone précédent,
  masque sur le bone déformé) donnent un skinning linéaire en chaîne FK. Exemple complet : [smode-ik-rig](https://github.com/gyomh/smode-ik-rig)
  (IK Deform).
- **Subdiviser l'axe** sinon rien à plier : `CapsuleGeometryGenerator.heightPrecision` (1 par défaut) ; `Precision2d` /
  `Precision3d` (`x`, `y`, `z`, case `uniform` à décocher d'abord, sinon tout change ensemble) ; `precision` scalaire pour
  Rectangle / Circle / Star.
- Générateurs de géométrie existants (`createObject`) : Capsule, Box, Plane, Sphere, Cylinder, Torus, Circle, Helix, Star,
  Text, Particles, Rectangle. Capsule : l'origine du calque est l'extrémité basse. Les positions de sommets ne sont pas
  lisibles en Python (`generator.positions` opaque) : vérifier par capture de la fenêtre Smode.

### Scripts qui s'auto-installent (rig IK) — confirmé R15 (07/10/2026)

- **Se déplacer soi-même** : `copie = script.clone()` (copie source + variables), `groupe.tools.append(copie)`,
  puis retirer l'original de `parent.tools` en le retrouvant avec **`is`** (`parent.tools[i] is script`).
  `getUniqueIdentifier()` n'est pas convertible en Python (`Unable to convert ... juce::Uuid`).
- **Écrire dans un script depuis un autre code** : `tool.script.sourceCode.set(src)` recompile et exécute une fois ;
  `tool.execute.trig()` = une exécution (utile pour tester image par image ; `script.numExecutions` reste fixe si le
  script ne tourne pas tout seul).
- **Un `Parameter` de ParameterBank lié (`ParameterLinkTarget`) repose sa propre valeur sur la cible à chaque mise à
  jour** : écrire seulement la variable du script est annulé (ex. un bouton `Create Rig` remis à False). Écrire aussi
  dans les Parameters dont `p.targets[k].target.get() is var`. Inversement, un champ de bank n'est pas rempli quand on
  remplit la variable côté script : écrire `p.value.set(...)` aussi.
- **`WeakPointer(Layer).set(None)` est refusé** (TypeError) : pour vider des emplacements, vider l'`OwnedVector`
  (`removeAt`) et y ajouter de nouveaux `Oil.createObject('WeakPointer(Layer)')`.
- **Variables de script vectorielles** : `Oil.createObject("OwnedVector(Boolean)")` (+ `append(Oil.createObject('Boolean'))`)
  fonctionne ; un élément peut être la cible d'un `ParameterLinkTarget` (`lt.target.set(vec[i])`).
- Les écritures de valeur de Parameter faites par l'API ne se propagent au script qu'à la mise à jour suivante de
  Smode (pas dans le même appel) : pour tester, écrire directement la variable du script.

## Fichiers 3D importés, textures image et compos de matériau (R15, 08/10/2026)

Vérifié en construisant un workflow Blender -> Krita -> Smode (pièces FBX, une texture image par pièce).

- **Importer un FBX par script** (l'import de l'interface fait pareil) : un `Group3dLayer` dont `.tools` contient un
  `MaterialBank` ; un `GeometryLayer` par pièce avec `generator = Oil.createObject("Scene3dFileGeometryGenerator")`
  (`gen.file.path.set(r"C:\...\modele.fbx")`, `gen.subGeometryToUse.set("NomDuNoeud")` - le nom du nœud dans le fichier) et
  `renderer = ReferenceGeometryLayerUser` qui pointe un matériau de la banque (voir *Matériaux partagés*). Tout construire
  hors de la Compo, ajouter le groupe en dernier.
- **`useLocalPlacement`** (**faux** par défaut sur un générateur créé par script ; l'import de l'interface le met à **vrai**) :
  - `vrai` : la géométrie est dans le repère local du nœud (pivot = origine du nœud, par ex. une articulation). La
    `placement.position` du calque doit porter la position du nœud - à poser soi-même. C'est ce qu'il faut pour un rig.
  - `faux` : la géométrie arrive déjà décalée par la transformation du nœud du fichier. Ajouter la position sur le calque
    la **compte deux fois** (pièces écartées).
  - La `worldMatrix` d'un calque ne reflète que son propre placement et est **périmée pendant une évaluation** après un
    changement : la relire dans un appel suivant.
- **Fichier ré-exporté** : remettre le même `file.path` ne le recharge **pas** ; appeler `gen.file.reload.trig()`.
- **Export FBX Blender** (Y haut pour Smode) : *Apply Transform* (`bake_space_transform=True`) avec
  `apply_scale_options='FBX_SCALE_ALL'` donne des sommets en mètres, une échelle de nœud de 1 et **aucune rotation de
  -90° en X**. Avec `FBX_SCALE_NONE` / `FBX_SCALE_CUSTOM`, le fichier contient des centimètres + une échelle de nœud de 0,01,
  que Smode n'applique pas en placement local (pièces 100 fois trop grosses, empilées). Sans « bake », chaque nœud porte une
  rotation de 90° en X.
- **Texture image** : `Oil.createObject("ImageFileTextureGenerator")`, `gen.file.path.set(str)`. `sourceResolution` vaut
  0x0 et `liveStatus` est `uninitialized` jusqu'à l'évaluation suivante (relire dans un appel suivant).
- **Map de matériau en Compo** (pour garder FX / échelle accessibles) : `mat.components[0].map = compo`, avec `compo =
  Oil.createObject("Compo")` - `rasterizer.resolution.preset.set(40)` avant width/height - et le `generator` de son calque
  réglé (`ImageFileTextureGenerator`, `CheckerBoardTextureGenerator`, `UniformTextureGenerator`). `obj.clone()` copie en
  profondeur un matériau ou une Compo : les copies sont indépendantes (vérifié en changeant la taille d'un damier sur une).
- **Cache des références** : après remplacement des maps d'un matériau par script, les calques qui le référencent gardent
  l'ancien contenu tant que `layer.renderer.referencer.reloadInstance.trig()` n'est pas appelé.
- `CheckerBoardTextureGenerator.size` se lit en pourcentage : `size.width.set(4.0)` affiche `Canvas2dSize(400, 400)`.
- **Piloter les paramètres d'un Script de l'extérieur** : `tool.script.<nom>` n'existe **pas** (seulement dans le Script) ;
  utiliser `tool.dynamicVariables[i]`, en cherchant l'indice par `getFriendlyName()` (ex. « Reset Rig »).

## Références de fichiers, Media Directories et relink (R15, 08/10/2026)

Vérifié en relinkant un projet de 136 médias (vidéos ProRes + PNG) après rangement des dossiers sur le disque.

- **Pas de fonction relink** dans l'interface ni dans la doc. Les DLL contiennent une commande « Relocate media
  directory » (clic droit sur un Media Directory, non testée) qui ne sert que si l'arborescence interne est inchangée.
- **Chemin stocké** : chaque fichier est un `FileReference(VideoFileContent)` (vidéo) ou `FileReference(Color2dMipmaps)`
  (image), en général `layer.generator.file`. Ses variables : `path` (String), `reload` (Trigger), `file`
  (`WeakPointer(File)`). `path` vaut `NomDuMediaDirectory/sous-dossier/fichier` : le premier segment est le **nom** du
  Media Directory, pas un chemin disque.
- **Fichier introuvable** : `ref.file.get().getOilClassName()` vaut `MissingFile` (affiché `<Missing File>`). Trouvé :
  `VideoFile` / `ImageFile`, avec `.nativeFile` (chemin disque absolu via `str(fo.nativeFile.get())`).
- **Relink** : `ref.path.set("NouveauMediaDirectory/sous-dossier/fichier")` suffit : le fichier est résolu tout de
  suite (pas besoin de `reload`). Vérifier l'existence sur disque avant (`os.path.exists`), puis relire la classe de
  `ref.file.get()`.
- **Trouver toutes les références** : parcours générique de l'arbre depuis `script.project` avec `getNumVariables()` /
  `getVariable(i)` / `getVariableName(i)`, plus `len(o)` / `o[i]` pour les vecteurs et `.get()` sur les
  `OwnedPointer` (les generators de Compo sont derrière). Dédupliquer par `getUniqueIdentifier()` **seulement s'il est
  non nul** (sinon le parcours s'arrête après quelques objets) et ignorer les types primitifs (`String`, `Boolean`,
  `Real`...). ~62 000 objets parcourus en quelques secondes sur un projet de spectacle.
- Une variable posée sur `script` depuis le pont n'est pas acceptée (`AttributeError` sur `_cppSmodeSDK.Element`) :
  pour garder des objets d'un appel à l'autre, utiliser `builtins`.
- **Liste des Media Directories** : `%APPDATA%\Smode Compose\configurations\Data_<version>.configuration`
  (ex. `Data_15_8`), blocs `{name = "...", directory = "C:\\...", readOnly = true}` (échappements `\\`). Smode
  l'écrit **avec quelques secondes de retard** après un ajout dans l'UI : un script qui la lit juste après peut
  ne pas voir le nouveau dossier. Pas d'accès direct trouvé via `Oil` (seulement `Oil.getObject(space, uuid)`).
- **Chemin absolu accepté** : `ref.path.set(r"G:\dossier\fichier.wav")` résout le fichier hors de tout Media
  Directory ; Smode le réécrit avec des `/` et le **conserve après fermeture / réouverture** (non portable).
- **Autres types de `FileReference`** : `FileReference(AudioFileContent)` (→ `AudioFile`),
  `FileReference(Group3dLayer)` (FBX importé, une par calque du groupe → `Scene3dFile`),
  `FileReference(GeometryLayerUser)` (path vide, à ignorer).
- **Fichier fraîchement copié sur le disque** : juste après `shutil.copy2` + `ref.path.set(...)`, la
  référence reste souvent `MissingFile` (indexation différée). Appeler `ref.reload.trig()` et revérifier dans
  un appel / une exécution **suivante** ; 2-3 passages peuvent être nécessaires.
- **Scene d'une référence** : les Scenes de premier niveau sont les calques de classe `Scene` dans
  `masterScene.layers` (la `masterScene` n'a pas de label) ; à repérer pendant le parcours de l'arbre.
- `getUniqueIdentifier()` d'un `PythonScriptTool` lève `TypeError ... juce::Uuid` : entourer d'un try (le
  parcours générique le fait déjà) ; pour retrouver un tool, comparer plutôt `script.sourceCode`.

## Interface web servie par un Script (R15, 08/10/2026)

Modèle validé avec [smode-filemanager](https://github.com/gyomh/smode-filemanager) (`Smode_Filemanager_GUI.py`) :
une vraie interface graphique pour un Script, sans rien installer.

**Piège : un serveur périmé garde le port (R15, 17/11/2026).** SMODE peut donner à un Script en marche des **globals
neufs** (son dict d'état repart de zéro) pendant que le fil du serveur de l'ancien état continue. `ThreadingHTTPServer`
active `SO_REUSEADDR`, ce qui sous Windows laisse un **second serveur s'ouvrir sur le même port** : l'ancien, dont l'état
ne bouge plus, répondait « le Script ne traite plus les demandes » alors que le Script tournait (trouvé : 3 copies de
l'état en mémoire, la plus vieille figée depuis 3 h, qui tenait le port). Correctif : garder les serveurs dans un
registre qu'aucune remise à zéro des globals ne touche (`sys.modules`, par ex. `sys.modules["_mon_registre"] =
types.ModuleType(...)`), arrêter ce qui sert le port avant de démarrer, et `allow_reuse_address = False` sur la classe du
serveur pour qu'un port encore pris échoue franchement. Pour trouver les copies : `gc.get_objects()` filtré sur les clés
du dict d'état.
**Revu (R15, 24/11/2026)** : un Script dont le nouveau code ne démarre plus aucun serveur avait encore deux serveurs de
son ancien code qui répondaient (deux ports), démarrés avant que ce code les range dans un registre : rien de ce que tient
le nouveau code ne les atteint. Trouvés par le nom de leur classe (`type(o).__name__` sur `gc.get_objects()`), fermés par
`shutdown()` + `server_close()` ; sinon ils vivent jusqu'au redémarrage de SMODE.

- **Script en Launch Mode « At Every Update »** : il démarre une fois un `ThreadingHTTPServer` sur `127.0.0.1`
  (état gardé dans un global, ex. `_FMG`) puis, à chaque frame, traite une `queue.Queue` de tâches Oil.
- **Mettre un tel outil au repos** : `launchMode.set(0)` (Manual) arrête l'exécution à chaque frame, c'est elle qui
  coûte du temps d'image, mais le thread du serveur continue et la page reçoit toujours ses réponses (mesuré : mêmes
  réponses, environ 0,5 s au lieu de 0,3 s). `launchMode.set(4)` (At Every Update) le relance aussitôt, sans
  redémarrer le serveur. Un hôte peut donc laisser en At Every Update le seul outil dont l'interface est affichée, et
  les autres en Manual. Valeurs de `PythonScriptTool.launchMode` : 0 manual, 3 atParameterChange, 4 atEveryUpdate.
- **Oil seulement sur le thread principal** : le thread HTTP pose une tâche (`{"task", "arg", "done": Event}`) et
  attend l'`Event` ; la frame suivante l'exécute. Le travail lourd **sans Oil** (`os.walk`, copie de fichiers par
  blocs avec progression) reste dans un thread : Smode ne gèle pas.
- **Les globals sont partagés entre Scripts** : préfixer tout (`fmg_...`, `_FMG`) pour ne pas écraser les fonctions
  d'un autre Script du projet.
- **Mise à jour du code** : le module est réexécuté à chaque frame avec le nouveau `sourceCode`, donc les fonctions
  appelées par le serveur sont toujours les dernières ; redémarrer le serveur seulement si une constante de version
  ou le port change. Avec le code gardé dans une chaîne exécutée une fois (voir « Smode reconstruit le Script à
  partir de son texte à chaque exécution »), réexécuter la chaîne quand elle change.
- **Un serveur par port sous Windows** : `HTTPServer` met `allow_reuse_address = True`, et sous Windows
  `SO_REUSEADDR` laisse un second serveur prendre un port déjà utilisé sans aucune erreur (par exemple un second Smode avec
  le même projet ouvert) : les connexions vont alors à l'un ou à l'autre. Mettre `allow_reuse_address = False`
  dans la classe du serveur pour obtenir l'`OSError` à la place.
- **Gros outils : l'interface hors de Smode**. Les threads d'un Script tournent sous le verrou Python de Smode et la
  source est reconstruite à chaque frame : pour un gros outil, mettre l'interface et le travail long dans un programme
  séparé (son propre Python), et garder dans Smode un court agent « At Every Update » qui exécute une liste fixe de
  tâches Oil nommées, demandées sur `127.0.0.1` (jamais de code reçu en HTTP). Le Script peut lancer le programme
  avec `os.startfile` (depuis un thread). Un `.pyw` est lancé par le lanceur `py`, qui prend le Python installé le
  plus récent (éventuellement 32 bits) : une première ligne `#!python3.11` choisit la version.
- **Fenêtre d'application** : `msedge.exe --app=http://127.0.0.1:<port> --window-size=1400,900` ouvre une fenêtre
  sans barre d'adresse (Edge est présent sur Windows 10/11).
- **Sécurité** : écouter `127.0.0.1` seulement, refuser un en-tête `Host` autre que `127.0.0.1` / `localhost` (DNS
  rebinding) et un `Origin` étranger ; ne pas exposer d'exécution de code arbitraire.
- **Choix de dossier natif** depuis la page : lancer PowerShell en `-STA` avec `System.Windows.Forms.FolderBrowserDialog`
  (fenêtre propriétaire `TopMost`) par `subprocess` depuis le thread HTTP ; afficher dans l'Explorateur :
  `explorer /select,<fichier>`. Les liens `file:///` sont bloqués par les navigateurs (téléchargement ou ouverture
  dans le navigateur).
- **Listes déroulantes** : la surbrillance d'un `<select>` natif ouvert est imposée par Windows (gris) et ne
  suit pas les couleurs de la page ; pour une interface cohérente, dessiner sa propre liste (bouton + panneau) en
  gardant le `<select>` caché comme modèle (valeur + événement `change`).
- **Le serveur survit à la fermeture du projet** : threads, sockets et globals Python restent en mémoire pendant
  toute la session Smode ; à la réouverture, le Script retrouve son serveur déjà lancé (un « au premier démarrage du
  serveur » ne se redéclenche donc pas). Pour réagir à un redémarrage du Script (projet rouvert, Script ajouté, repassé
  en At Every Update), noter l'heure à chaque exécution : un trou de plus de quelques secondes = redémarrage. À ce
  moment, oublier les références Oil gardées en cache (elles appartiennent à l'ancien projet).
- **Script reconstruit (vérifié R15, 22/11/2026)** : quand un outil renvoie le code d'un Script (nouvel objet
  `PythonScriptTool`, autre `id()`), l'état Python gardé pour l'ancien reste vivant : ses threads continuent et sa
  socket UDP reste liée. Un `bind` exclusif (`SO_EXCLUSIVEADDRUSE`) du nouveau échoue alors sans bruit (message seulement
  dans la console) et il ne reçoit plus rien. Parade : chaque état note l'heure de sa dernière image ; le nouveau
  reprend tel quel l'objet socket d'un état qui ne tourne plus (plus d'image depuis 1 s), et réessaie le `bind` à chaque
  image. Un `Parameter(Trigger)` avec `SetConstantLinkModifier` (True) vers un `Oil.Boolean` d'un autre Script, que ce
  Script remet à False après lecture, donne bien un événement par frappe (en usage réel).
- **Compteur d'exécutions** : `tool.script.numExecutions.get()` compte les exécutions de cette instance du Script
  (une par frame en At Every Update, ~47/s mesuré).
- **API en POST uniquement** : une page web étrangère peut déclencher un GET sans en-tête `Origin`
  (`<img src="http://127.0.0.1:...">`) ; un POST de sa part porte toujours son `Origin`, qu'on refuse.
- **Fichier .py en ASCII** : la façon dont Smode décode un .py glissé dans le projet n'est pas vérifiée ; par prudence,
  écrire les caractères accentués en séquences `\uXXXX` (chaînes Python, et JS du HTML).
- **Vérifier l'interface sans toucher la fenêtre de l'utilisateur** : `msedge --headless=new
  --user-data-dir=<dossier temporaire> --lang=fr --window-size=1400,900 --virtual-time-budget=8000
  --screenshot=capture.png http://127.0.0.1:<port>/` (`--lang` fixe `navigator.language`).

## Widget Tool (R15, 09/10/2026)

Surface de contrôle personnalisée (élément Tool, SMODE 10+), construite dans le **Widget Editor**
(mode EDIT, glisser-déposer). La doc publique fait 5 lignes ; tout ce qui suit a été trouvé en live.

**Structure (seulement 2 classes de widget concrètes, confirmé dans `api-Smode.dll`) :**
```
WidgetTool (dans .tools d'une scène/compo ; a aussi runOnServer)
└─ groupDefinition : GroupWidgetDefinition   target (= le WidgetTool lui-même), bounds, caption
   └─ definitions : OwnedVector(WidgetDefinition)   # WidgetDefinition = abstraite
        ParameterWidgetDefinition   target  : ObjectWeakPointer (élément OU variable)
                                    bounds  : PixelRectangle (position.x/y, size.width/height), pixels absolus
                                    caption : String  -> stockée mais NON affichée (voir plus bas)
```
- **Viser la VALEUR, pas l'élément.** `d.target.set(param.value)` / `state.apply` /
  `bank.applyNext` / `layer.opacity`. Déposer un élément (`ParametersState`, `ParameterBank`) donne
  une case vide avec une icône. Déposer un élément `Parameter` marche (titre = son label) mais
  n'affiche pas l'état « piloté ».
- `str(d.target)` affiche `''` tant que la définition n'est pas dans le document — pas une erreur :
  `d.target.get()` renvoie la variable ; après l'append, affiche `@space/<uuid>/value`.
- **Titre affiché = nom de la cible** : label de l'élément (`Opacity (reel)`) ou nom de la variable
  (`Value`, `Apply`, `Apply Next`). `caption` est ignorée pour les widgets de paramètre, et **pas de
  renommage** dans l'UI (clic droit en mode EDIT = Delete seulement ; « Change Caption » existe dans
  `Designer.dll` mais n'est pas accessible). Contournement : un widget visant l'élément `Parameter`,
  haut de 24 px, posé sur la barre de titre du widget de valeur, comme étiquette.
- **Aspect du widget = type + forme du cadre**, pas de choix de style : Percentage dans un cadre
  haut = fader vertical, cadre carré = potard ; HsvColor = roue chromatique ; Trigger = bouton. Un
  Percentage piloté par un Link a un **cadre vert** et est en lecture seule. `UnboundedPercentage`
  (ex. `scaleFactor.width`) n'a pas de max → champ numérique, jamais de fader (passer par un
  `Parameter(Percentage)` borné de banque).
- **Ordre Z = ordre de `definitions` : le dernier est dessiné au-dessus.** Réordonner en
  reconstruisant : créer des copies (target, bounds, caption) avec `defs.append` /
  `defs.insert(i, obj)`, puis `defs.removeAt(ancien)`. Script prêt : `Widget_ZOrder_GYOMH.py`
  (premier plan / arrière-plan / monter / descendre + tri auto par surface).
- **Un `GroupWidgetDefinition` imbriqué n'est pas rendu** (cadre vide, sans légende, enfants cachés).
- Limites : pas de défilement/zoom dans le canvas (ce qui sort de la fenêtre est inaccessible),
  mise en page absolue, pas d'accès distant/web (l'API HTTP de `NetworkPlugin.dll`, `/api/live/...`,
  ne sert pas les widgets). Atout : le panneau est enregistré dans le projet/la compo et survit aux
  renommages.
- Exemple officiel : `packs/Features/Misc/WidgetTool.compo` = un WidgetTool affichant les macros
  d'une `ParameterBank` (FADER 01...), chacune pilotant plusieurs cibles via `ParameterLinkTarget` +
  courbes `FunctionLinkModifier`/`KeyframeFunction`. Le widget n'est qu'une vue de la banque.

- **Construire des panneaux par script** (script prêt : `Widget_Builder_GYOMH.py`, un panneau par
  `ParameterBank`) :
  - Un script peut viser des **variables que l'UI ne permet pas de glisser** : `bank.applyPrevious` /
    `applyNext` / `applyRandom` / `saveAsNew`, `currentStateIndex`, ou la valeur d'un
    `Parameter(UnboundedPercentage)` (l'UI refuse de la déposer). On peut créer n'importe quel
    `Parameter(<Type>)` (`Parameter(UnboundedPercentage)`, `Parameter(PositivePixels)`...) : donner au
    monitor le type de la propriété surveillée.
  - Tailles trouvées : bouton réduit à 104x56 (barre de titre + bouton, 112 pour « Apply Previous ») ;
    un champ de valeur tient en 104x56 (Percentage compris : pas de potard à cette hauteur) ; fader
    104x272 ; roue de couleur 272 de large. L'éditeur travaille sur une grille de 8 px : 8 px = écart minimum.
  - **Reconstruire en remplaçant le WidgetTool, pas par `definitions.clear()` + remplissage** : quand le
    panneau est ouvert dans le Widget Editor, l'éditeur réécrit sa copie en cache (anciennes positions)
    par-dessus une liste vidée puis remplie. Un WidgetTool neuf (l'ancien supprimé) s'affiche
    correctement, éditeur ouvert ou non.
  - Supprimer `WidgetTool`, `ParameterBank` et `LinkBank` de `container.tools` avec `removeAt(k)`
    (index trouvé par `container.tools[k] is obj`) marche sans crash (Links d'abord, puis banques, puis
    panneau). Marque cachée pour retrouver un panneau renommé : `groupDefinition.caption` (stockée,
    jamais affichée).
  - Un `Parameter` de banque **avec des cibles** reçoit un nom automatique d'après sa cible et **ne peut
    pas être renommé dans l'UI** (`p.label.set()` marche par script) ; un Parameter **sans cible** (ex. un
    monitor) se renomme dans l'arbre. Associer un monitor à sa propriété d'une construction à l'autre :
    `str(link.source.target)` (`@space/<uuid>/scaleFactor/width`) est stable.

**Transitions entre états de banque** : pas de durée sur le State — ajouter un modifier **Dynamic**
dans `ParameterLinkTarget.modifiers` du paramètre de banque (ou `Parameter.modifiers`) :
`SmoothLinkModifier` (`positiveSpeed`/`negativeSpeed`), `InertiaLinkModifier` (`maxSpeed`,
`acceleration`), `BounceLinkModifier` (`speed`, `adaptationSpeed`), aussi `Extrapolate`,
`Derivative`, `InterpretSpeed` ; commun : `bypassModifierAboveDelta`. `DynamicLinkModifier` est
abstraite. Le fader de la banque saute ; seule la cible glisse.

**Fader « monitor » de la valeur réelle (lissée)** : un `Parameter(Percentage)` dans une banque
séparée (les states ne le capturent pas) + un `Link` dans une `LinkBank` :
`source = ParameterLinkSource` (`target.set(vraieVar)`), `targets.append(ParameterLinkTarget)` avec
`target.set(monitor.value)`. Marche par script. Un Link ne transmet que les **changements** de sa
source (`numChanges`) : le monitor garde son ancienne valeur tant que la source n'a pas bougé une
fois. Piège : un layer a sa propre `opacity` ET son générateur en a une autre (même nom dans l'arbre).
- `ParametersState` : `apply` (Trigger), `values` = `Map(WeakPointer(Parameter), Object)`.
  `ParameterBank` : `states`, `currentStateIndex`, `currentState`, `applyPrevious`, `applyNext`,
  `applyRandom`, `saveAsNew`, `recording`, `loop`.
- Propriétaire d'une variable : `var.isChildOf(element)` marche (un élément est enfant de lui-même)
  — utilisé pour nommer les widgets « Paramètre > Value ».

## Export vidéo depuis un script (R15, 11/10/2026)

L'API existe (`SmodeSDK.SceneVideoExportTask()` est un helper officiel dans `site-packages/Smode/SmodeSDK.py`),
mais **lancer l'export depuis Python dépend de la licence**.

- Classes (`Plugins/VideoExport.dll`) : `SceneVideoExportTask` / `CompoVideoExportTask` +
  `SceneVideoExportUserSettings` / `CompoVideoExportUserSettings` : `begin` / `end` (`Seconds`), `timeBase`
  (`VideoTimeBase`), `speed`, `fileName`, `outputDirectory` (`NativeDirectory`), `startImmediately`,
  `soundAlert`, `fileExporter`, `targets` (`VideoExportTargetSelection` : `selectedScopes` / `selectedLeaves`,
  `ObjectSelection` avec `insert()`) ; la version Compo a aussi `resolution`. `task.parameters`
  (`VideoExportParameters`) : `documentToClone` (le projet), `rootExportedElement` (l'élément dont la timeline
  principale est exportée, ex. une Scene), `settings` (`OwnedPointer`, affectation directe).
- Exporters (`Plugins/AVStreaming.dll`), à placer dans `settings.fileExporter` / `.videoExporter` /
  `.audioExporter` (`None` = sans audio) : conteneurs `FFMPEGQuicktimeAVFileExporter` (défaut),
  `FFMPEGMPEG4AVFileExporter`, `FFMPEGMatroskaAVFileExporter`, `FFMPEGAVIAVFileExporter`,
  `FFMPEGWAVAVFileExporter`, `ImageSequenceAVFileExporter` ; vidéo `FFMPEGProResVideoExporter` (`profile`,
  `colorSpace`), `FFMPEGHapVideoExporter` (défaut), `FFMPEGH264NvencVideoExporter` / `FFMPEGH264AmfVideoExporter` /
  `FFMPEGH264AutoVideoExporter` / `FFMPEGOpenH264VideoExporter` (`bitrate`, `profile`...),
  `FFMPEGQuicktimeMJPEGVideoExporter`, `FFMPEGQuicktimeAnimationVideoExporter` (`exportAlpha`),
  `ImageSequenceVideoExporter` (+ `Png` / `Jpeg` / `Targa` `FreeImageFileExporter`) ; audio `FFMPEGAACAudioExporter`,
  `FFMPEGAC3AudioExporter`, `FFMPEGFLACAudioExporter`, `FFMPEGPCMAudioExporter` (`numChannels`, `timeBase`).
- File de tâches : `engine.tasks.group` (`RootGroupTask` : `tasks`, `paused`, `sequential = False` par défaut).
  Malgré cela, les exports vidéo en file sont rendus **l'un après l'autre**, pas en parallèle (constaté, R15,
  14/10/2026).
- **Verrou de licence** : tout ce qui précède se construit, mais `engine.tasks.group.tasks.append(task)` lève
  `ValueError('your license does not allow to export using python')` (contrôle dans `Plugins/Python.dll`)
  avec une édition Smode Compose + une licence « 4K Video Export (Pro Codec | No Watermark) ». La licence qui
  l'autorise n'a pas été vérifiée. La licence courante se lit : `engine.licensing.features` (`videoFileExport`,
  `videoFileExportPro`, `videoFileExportUnwatermaked`, `videoFileExportMultiTarget` = plusieurs cibles dans un
  même export, `maxVideoFileExportWidth/Height/Pixels`...) et `engine.licensing.licenses` (`editionProduct`,
  `videoExportProduct`).
- Les réglages de la fenêtre **File > Export Video** sont un objet côté GUI (sauvés dans
  `AppData\Roaming\Smode Compose\configurations\Kiwi_<version>.configuration`, clé
  `sceneVideoExportUserSettings` : dernier nom de fichier, dossier de sortie, end...), inaccessibles depuis Oil.
- **Tâches d'export créées par l'UI** (R15, 14/10/2026), lisibles par script dans `engine.tasks.group.tasks` :
  - chaque Ok de la fenêtre ajoute une `SceneVideoExportTask` nommée `Video Export of <fichier projet> > <fileName>`
    (un Cancel n'ajoute rien : comparer les noms de tâches avant / après distingue les deux) ;
  - `state` (`TaskState`) : `uninitialized` (en attente, ex. Start Immediately décoché : `paused = true`), `running`,
    `terminated` ; `status.state` = `success` (sinon `status.message`) ; `progressionString` ex.
    `679/1001 Frames 13.58s /20.02s (Remaining time: 16 secs)` puis `Done: 1001 Frames exported` ;
    `startTimeSinceEpochMs` (0 tant qu'elle n'a pas démarré) ; **aucune heure de fin** (la noter soi-même à
    l'apparition de `terminated`) ;
  - les tâches terminées **restent dans la liste** jusqu'à leur retrait dans le menu Tasks ;
  - `progression` est un `Percentage` : **`.get()` renvoie une fraction 0..1** alors que `toString()` affiche
    0..100 (`0.678` / `67.832`) ;
  - `parameters.documentToClone` est le `ProjectDocument` vivant (`script.project.isChildOf(doc)` est vrai) et une
    tâche en pause reste `uninitialized`, pourtant **le rendu est l'état du projet au clic sur Ok** : un projet
    modifié ensuite (autre Scene activée, timeline principale reconstruite) ne change pas un export lancé plus
    tard depuis le menu Tasks (vérifié sur le fichier rendu). Préparer l'export suivant juste après un Ok est sûr.
- Sur le disque, les espaces du nom de fichier deviennent `_` (`TEST_Scene 1_v1` -> `TEST_Scene_1_v1.mov`).
- `PythonScript.executeDuringExports` (sur `tool.script`, `False` par défaut) : les Scripts de la copie exportée du
  projet ne tournent pas pendant le rendu.
- **Cibles d'export** = Content Maps et Processors seulement : une zone de ContentMap ne s'exporte pas seule. Pour
  exporter une zone, ou un assemblage de zones / de Content Maps, on construit un Processor (voir *Zones, cibles des
  calques et Processors* plus haut), par exemple un Processor par écran.
- **Après l'Ok, un export qui charge ses médias bloque le fil principal de Smode** (17 s vus sur un projet de
  spectacle avec de longs clips vidéo) : les Scripts « At Every Update » ne tournent pas pendant ce temps. Un Script
  qui détecte une réouverture du projet par un trou entre deux images ne doit pas prendre cette pause pour une
  réouverture (comparer plutôt le nom du projet).
- **Exporteurs décrits par Oil** (R15, 18/10/2026) : `Oil.createObject(nomDeClasse)` en construit un (rien n'est
  exporté) ; `getFriendlyName()` donne le nom affiché dans la fenêtre Export Video, et ses variables
  (`getNumVariables` / `getVariable(i)` / `getVariableName(i)` / `getFriendlyName()`) donnent ses options dans
  l'ordre :
  - conteneurs (`...AVFileExporter`) : Apple QuickTime, Audio Video Interleaved, MPEG-2, MPEG-4, Matroska,
    Windows Media (`audioExporter`, `videoExporter`), Image Sequence (`audioExporter`, `videoExporter`,
    `audioFileExporter`), audio seul : Waveform Audio, Audio IFF, Free Lossless Audio Codec ;
  - vidéo : Apple ProRes (`cpuUsage`, `profile`, `colorSpace`), Hap (`cpuUsage`, `profile`, `numChunks`), Hap (GPU or
    Squish encoder) (`profile`, `numChunks`, `encoderQuality`), Nvenc H.264 (`bitrate` "40000k", `preset`,
    `profile`), AMF H.264 (`qualityPreset`), H.264 (best available) (`encodingQuality`), Open H.264, QuickTime
    MJPEG, QuickTime Animation (`exportAlpha`), Windows Media Video, Image Sequence (`imageFileExporter`) ; toutes ont
    `timeBase` et `resolution` (réglés par l'export) ;
  - audio : AAC et AC-3 (`numChannels`, `cpuUsage`, `bitrate`), FLAC, PCM (`componentType`) ; `timeBase` 48000/1.
  - La fenêtre n'affiche pas toutes les variables (ProRes : Cpu Usage et Profile seulement ; `colorSpace` caché).
  - Un exporteur **possédé** par une tâche (`task.parameters.settings.fileExporter`, son `videoExporter`...) renvoie
    le nom de sa *variable* (« File Exporter », « Video Exporter ») : pour le nom du format, utilisez
    `Oil.createObject(obj.getOilClassName()).getFriendlyName()`.
- **Un export annulé dans Smode** (menu Tasks) : son `state` passe à `canceled`, puis la tâche disparaît de
  `engine.tasks.group.tasks`. Une tâche n'a pas de méthode d'annulation (`RootGroupTask` a `cancelable` /
  `pausable`, tous deux à `false`, et `sequential` = `false`).
- **Valeurs par défaut d'un exporteur fraîchement créé** (R15, 18/10/2026) : codec de chaque conteneur — Apple
  QuickTime et AVI : Hap ; MPEG-4 : H.264 (best available) ; MPEG-2 et Matroska : Open H.264 ; Windows Media :
  Windows Media Video ; Image Sequence : `ImageSequenceVideoExporter` avec `TargaFreeImageFileExporter` ; Waveform
  Audio et Audio IFF : audio PCM ; Free Lossless Audio Codec : audio FLAC ; `audioExporter` = `null` (pas d'audio)
  dans les conteneurs vidéo. Options : `cpuUsage` 75 %, `bitrate` H.264 / WMV / MJPEG "40000k", `bitrate` AAC / AC-3
  "300k", audio `numChannels` 2 et `timeBase` 48000/1, Hap `numChunks` 16, QuickTime Animation `exportAlpha` true ;
  valeurs par défaut des enums dans le tableau de *Enums : jamais deviner l'index*.
- **Variables d'une `SceneVideoExportTask`** : `name`, `paused`, `progression`, `progressionString`, `status`
  (`SuccessStatus`), `state` (`TaskState`), `relatedFile`, `startTimeSinceEpochMs`, `image` (`OwnedColor2dBuffer`),
  `parameters` (`VideoExportParameters` : `documentToClone`, `rootExportedElement`, `settings`), `renderingContext`
  (`OfflineRenderingContext`), `previousOnAir`. **Les réglages d'un export lancé depuis la fenêtre se lisent sur sa
  tâche** après l'Ok : `task.parameters.settings` (`SceneVideoExportUserSettings`) -> `fileExporter` -> son
  `audioExporter` / `videoExporter` et les valeurs de leurs options (par exemple `profile`, `colorSpace`, `cpuUsage`
  de ProRes).

## Découvertes d'un miroir complet de l'arbre (agent du Node Editor, R15, 13-16/11/2026)

Vérifié en écrivant un agent qui reflète tout l'arbre du projet (chaque calque, modifier et masque, faits à la main compris)
et le réécrit depuis un éditeur de nodes externe.

**Modifiers, masques, presets**
- **`Transform2dTextureModifier`** est le « Transform 2D » des menus de modifiers, appliqué par-dessus le placement du calque :
  `frame.position.x/.y` (fractions du canevas, 0,5 = centre), `frame.rotation` (radians), `frame.scale.scaleFactor.width/height`,
  `frame.horizontalFlip`, `frame.verticalFlip` ; son œil est `activation`.
- **`DepthOfFieldV8TextureModifier`** est le Depth of Field des menus ; `DepthOfFieldTextureModifier` est l'ancien (gardé pour
  ses presets). Même logique que `BlurV8TextureModifier` : quand une classe existe en `V8` et sans, la `V8` est l'entrée actuelle du menu.
- **Les modifiers n'ont pas de `clone()`** (les éléments si) : pour déplacer un modifier vers un autre calque, en construire un
  neuf avec les réglages lus sur l'ancien. Son œil (`activation`) et ses `masks` ne suivent pas tout seuls : les lire avant, les
  réécrire après.
- **Image d'un masque de calque** (`TextureLayerTextureMask.generator`) : `ParentInputTextureGenerator` = le « Parent Input » de
  l'interface (l'image du calque lui-même), ou un `ImageFileTextureGenerator`, un générateur de texture, un
  `ReferenceTextureGenerator` vers un élément partagé ; `generator.modifiers` porte les modifiers entre cette image et le masque.
  Écrire un masque déjà là **en place** (même classe : ses réglages ; autre forme ou image : seulement son `shape` / `generator`) :
  un masque affiché dans le viewer de masque de SMODE y reste, alors que remplacer l'objet renvoie le viewer sur le Show.
- **Les presets de SMODE sont des fichiers texte** : `<Smode>\packs\Standard Pack\Presets\<Bibliothèque>.presets\<Classe>.preset`
  (bibliothèques `Default`, `Advanced Presets`), texte Oil avec une racine `presets` = liste de `{name, state}`. Le sélecteur
  `preset` d'un modifier (`libraryName`, `presetName`) ne fait qu'enregistrer le choix : **poser `presetName` n'applique pas le
  preset**. L'appliquer soi-même : d'abord les valeurs d'un `Oil.createObject(cls)` neuf (défauts de SMODE), puis celles de l'état
  (sauter `label`, `activation`, `masks`, `intensity`, `preset`), puis écrire le sélecteur pour que l'interface affiche le nom.
- Une forme d'un `GroupShapeGenerator` (ses `generators`) : `merger` (énumération, comment elle se fond avec les formes du
  dessous) et `mergeOpacity` ; des modifiers `FillColor` / `EdgeColor` propres à la forme prennent le pas sur les couleurs du groupe.

**Renderers, solo, objets cachés**
- **SMODE rallume un renderer quelques images après l'entrée de son calque dans l'arbre** (insertion, ou clone posé ailleurs) :
  un `renderer.activation.set(False)` écrit dans le même appel est défait. Le réécrire 2 et 8 images plus tard.
- **Objet auxiliaire caché** : un objet 3D gardé seulement pour servir un autre calque (collision, émetteur) se cache avec son
  `renderer.activation` fermé et son `activation` à lui ouvert. Un calque éteint par son œil n'entre pas en collision avec les
  particules ; une référence vers lui émet depuis lui quand même. Le renderer revient quand un réglage le reconstruit : réécrire l'état.
- **Solo** (la flèche verte de l'interface) : `element.solo` (`get()` / `set(True)`), sur l'élément et sur chaque parent jusqu'au
  Show ; remettre chaque valeur précédente pour sortir du solo. `particlesCount` d'un calque de particules hors du rendu (solo
  ailleurs, œil fermé) reste figé.
- **« No Triangles information in geometry » sur un calque de particules** après un solo ailleurs : le sampler de position de
  l'émetteur (`generator.positions`) reste en erreur même quand le calque est de nouveau rendu. Remède : un sampler neuf de la
  même classe (`gen.positions = Oil.createObject(gen.positions.getOilClassName())`) et ses réglages de nouveau (ce que fait un
  changement de forme à la main). `liveStatus.toString()` est tronqué, `liveStatus.success.get()` donne le message entier.
- Un `PythonScriptTool` va dans les `tools` d'une Scene, d'une Compo (`compo.tools`), d'un `GroupLayer` ou d'un `Group3dLayer` :
  un Script peut vivre à chaque niveau de l'arbre ; `project.tools` porte ceux du projet.

**Particules : les règles au complet (R15, 15-16/11/2026)**
- Conditions : `AgeParticleCondition` (`threshold` 0..1 de la vie), `ColorParticleCondition` (`color`, `tolerance`),
  `CollisionParticleCondition` (`collidables.insert(layer)`, un calque 3D), `RandomParticleCondition` (`eventsPerParticle`),
  `CompositeParticleCondition` (`conditionA`, `conditionB`, `operation`), `NullParticleCondition` (toujours vraie). Pas de
  condition de groupe ni de masque : le groupe est le `groupFilter` de la règle (`enabled`, `value`).
- Actions : `AgeParticleAction` (`value`, `incremental` : False pose l'âge, True l'avance ou le recule), `BounceParticleAction`
  (`restitution`, `restitutionRandom`, `friction`, `traversalChance`, `spread` en radians), `ChangeGroupParticleAction` (`value`,
  `incremental`), `ColorizeParticleAction` (`color`), `EmitParticleAction` (`numParticles`, `lifetime`, `lifetimeRandom`, `speed`,
  `speedRandom`, `inheritParticleSpeed`, `directions`, sous-`actions`), `KillParticleAction`.
- **« Increase Group by 1 » dans un `EmitParticleAction` a envoyé les nouvelles particules deux groupes plus haut** (testé le
  15/11/2026 : une règle filtrée sur le groupe 3 les a attrapées, pas une sur le groupe 2). Leur donner un groupe absolu
  (`incremental` False, `value` n).
- Déplacer un émetteur, c'est déplacer son sampler, pas le calque : `PointPositionSampler.placement.position`,
  `PlanePositionSampler.placement.position`, `LinePositionSampler.segment.begin` / `.end`, `SpherePositionSampler.sphere.center` ;
  un `BoxPositionSampler` n'a pas de position propre (déplacer le calque).

## Modes de fusion, calques vidéo, séquences d'images, éléments partagés dans une Compo (R15, 17/11/2026)

- **Modes de fusion** : `layer.renderer.blendingMode` sur `TextureLayer`, `TextLayer`, `ShapeLayer` ; sur l'élément
  lui-même pour un `Group3dLayer` (`passThrough` par défaut) et une `Scene`. `GroupLayer` (groupe 2D) et `GeometryLayer`
  n'en ont pas sur le calque, mais les rendus de géométrie si (`renderer.blendingMode` de `SimplePoints`, `BoxPoints`,
  `ThickLines`..., `normal` par défaut ; additif = 12 `linearDodge` ; un script qui y passait un nom ne changeait rien, en silence,
  derrière son `try`) (R15, 22/11/2026). `toString()` donne le nom, `get()` l'index, **`set()` ne prend que l'index** (`set("multiply")` lève
  `TypeError`). Ordre (index 0 à 29) : `passThrough`, `replace`, `normal`, `dissolve`, `darken`, `multiply`, `colorBurn`,
  `linearBurn`, `darkerColor`, `lighten`, `screen`, `colorDodge`, `linearDodge`, `lighterColor`, `overlay`, `softLight`,
  `hardLight`, `vividLight`, `linearLight`, `pinLight`, `hardMix`, `difference`, `exclusion`, `subtract`, `divide`, `hue`,
  `saturation`, `color`, `luminosity`, `alpha` (vérifié : 0 passThrough, 2 normal, 5 multiply, 10 screen, 29 alpha).
- **Une `Scene` en `passThrough` n'applique pas ses propres modifiers** (`scene.modifiers`) : ils restent dans l'arbre
  sans effet à l'image. Le Show (`project.masterScene`) peut être en `passThrough` (vu ainsi sur un projet) : un outil qui pose un modifier
  sur la Scene entière la passe d'abord en `normal` (`blendingMode.set(2)`) (R15, 21/11/2026). Un calque de Compo
  (`TextureLayer` + `Compo`) était en `normal` sur ce même projet.
- **Calque vidéo par script** : `TextureLayer` + `VideoFileTextureGenerator` (`file.path`), `transport.player =
  StandalonePlayer()` avec `parameters.looping` ; `transport.play.trig()` quelques images après que le calque est dans
  l'arbre (état ensuite `playing`, `transport.position` en secondes).
- **Séquences d'images** : SMODE lit comme une vidéo un **dossier nommé `<nom>@<cadence>.imagesequence`** (son propre
  export le nomme ainsi : `ExplosionCartoon@50.imagesequence`). Par script : `VideoFileTextureGenerator.file.path` = le
  dossier. Les images dedans peuvent porter n'importe quel nom (vérifié : `x_00001.png`, `00001.png`, `shot_v2.0001.png`,
  toutes lues en 256 x 256, en lecture). Un dossier d'images ordinaire n'est pas lu : un outil peut le renommer ainsi
  (seulement s'il ne contient que la séquence : toute image du dossier devient une image de la séquence) ou créer à côté
  un dossier de liens physiques (`os.link`, instantané, sans place prise sur le même disque) ; renommer change la cadence.
  Un calque qui lit le dossier ne le gardait pas ouvert (renommé pendant la lecture, R15, 17/11/2026) ; un calque à qui
  l'on donne ensuite le nouveau chemin le lit aussitôt.
- **HAP pour SMODE (vérifié, R15, 17/11/2026)** : `ffmpeg -c:v hap -format hap_q|hap|hap_alpha -chunks 8` dans un `.mov`,
  largeur / hauteur complétées aux multiples de 4 (`pad=ceil(iw/4)*4:ceil(ih/4)*4:0:0:color=black@0`, `format=rgba`
  d'abord pour le HAP Alpha), son `-c:a pcm_s16le` : SMODE le lit avec `liveStatus` « success » (un H.264 1918 x 1078 est
  devenu un HAP Q 1920 x 1080). Une séquence d'images passe par une liste `ffconcat` (`duration 1/cadence` par image). Le
  même média en `.mp4` donne l'avertissement « Video (with or without Audio) mp4 support is experimental » ; une
  séquence PNG « The codecs that are supported officially by smode are... ». L'exporteur de SMODE est par défaut en
  QuickTime + Hap à 16 chunks.
- **Éléments partagés dans les outils d'une Compo** : il n'y a pas que les outils de Show qui contiennent des
  `SharedElement(...)` (un plugin peut garder ses médias dans les outils d'une sous-Compo). Un calque qui en montre un a
  un `ReferenceTextureGenerator` (nommé `[[<nom>]]` par SMODE) ; `generator.referencer.address.target.get()` est le
  contenu partagé (comparer avec `is`). Les entrées image d'un modifier ISF sont des `OwnedPointer(TextureGenerator)` de
  ses `dynamicVariables` : le même test de référence dit quel élément partagé chacune montre.
- **Parcours** : un calque Compo est un `TextureLayer` dont le `generator` est la `Compo` (`layers`, `tools`) ; le contenu
  d'un `SharedElement` est `.content`. `element.sourceElements` est une méthode (`sourceElements()`).

## Entrée OSC : liens pilotés par des messages OSC (R15, 23/11/2026)

- **Appareil** : un appareil OSC créé dans SMODE (Devices, « Create new OSC » : Receive sur un port local, Send vers un
  port distant) est un `JuceOscControlDevice` de `engine.devices.devices` (`engine` est une globale d'un Script).
  `identifier` affiche `127.0.0.1:6000<->127.0.0.1:5000` ; `lastReceivedMessage` (`String`) donne le dernier message
  reçu, ex. `oscReal /a/b/c [0] = 1` : pratique pour vérifier par script qu'un message est arrivé. `logMessages`, `mute`
  sont des `Boolean`.
- **Un lien piloté par OSC** (fait à la main, lu par script) : un `Link` d'une `LinkBank` (outils du Show ; le label de
  la banque est vide, SMODE affiche « Links »). `link.source` est une `SinglePrecisionDeviceLinkSource` (`Single
  Precision` dans l'interface) :
  - `source.device` est un `ControlDeviceSelector` : `deviceName` (`String`, le nom de l'appareil dans SMODE), `factory`
    (`"Remote Control"`), `address` (`FriendlyNetworkAddress`, `port` 1 par défaut) ;
  - `source.controllerIdentifier` est un `OwnedPointer` vers un `OscControllerIdentifier` : `path` (`String`, l'adresse
    OSC, choisie librement), `type` (`OscValueType`, `oscReal` pour un float), `argumentIndex` (`PositiveInteger`, quel
    argument du message) ;
  - choix d'`OscValueType` (rang pour `set()`) : `oscVoid` 0 (un message sans argument), `oscInteger` 1, `oscString` 2,
    `oscReal` 3, `oscBlob` 4, `oscColor` 5 (le tag OSC `r`, RGBA). `set(6)` passe sans erreur et affiche `6` : vérifier
    le rang avant de le poser ;
  - `source.lastSetValue` : la dernière valeur reçue (un float pour `oscReal`) ; `source.modifiers` : modifiers du lien
    côté source.
  - `link.targets[0]` est un `ParameterLinkTarget` ordinaire (`target` = la variable, `modifiers`), comme pour tout lien.
- **Mesuré** : un message UDP envoyé hors de SMODE (socket simple, sans bibliothèque) vers le port Receive de l'appareil
  atteint la cible tout de suite ; `lastReceivedMessage` et `lastSetValue` le montrent.
- **Tête de lecture d'une cue** : un lien vers `cue.transport.position` (`Seconds`) prend des **secondes**, pas 0..1 de
  la cue : une cue de 4 s veut 0..4. Normaliser (0..1 → 0..durée) demande un modifier sur le lien, tenu à jour avec la
  durée de la cue.
- **Fragile** : supprimer l'élément visé par un lien supprime le lien ; refaire l'élément ne le ramène pas. Un script qui
  compte sur des liens OSC doit les posséder : les vérifier à chaque passage et refaire ceux qui manquent.
- **Réglages de l'appareil** : `device.identifier` est un `SocketDeviceIdentifier` : `factory` (`"OSC"`), `receive`,
  `localInput` (`"127.0.0.1:6000"`), `reuseLocalPort`, `send`, `remoteOutput`, `broadcast`. Le nom donné à l'appareil dans
  SMODE (celui que garde `device.deviceName` d'un lien) n'est pas une variable de l'appareil ; `getFriendlyName()` donne ses
  adresses (`127.0.0.1:6000<->127.0.0.1:5000`).
- **Créer un lien OSC par script** (ça marche, 23/11/2026) : `Oil.createObject("Link")`, sa `source` un
  `Oil.createObject("SinglePrecisionDeviceLinkSource")` avec `device.factory.set("Remote Control")`,
  `device.deviceName.set(<nom de l'appareil>)` et `source.controllerIdentifier = Oil.createObject("OscControllerIdentifier")`
  (`path`, `type.set(3)`, `argumentIndex.set(0)`) ; puis ses `ParameterLinkTarget` (modifiers d'abord, `target` en dernier) et
  `linkBank.links.append(link)`. Les objets Python d'une variable gardent leur identité (`lt.target.get() is
  cue.transport.position` vaut `True` au passage suivant) : une synchro peut comparer et laisser en place ce qui est juste.
- `RemapLinkModifier` n'est pas un modèle (`RemapLinkModifier(Real)` n'existe pas) : `inputRange` / `outputRange`
  (`Interval` : `begin`, `end`), `inverse`. Sur la cible d'un lien, il change un 0..1 OSC en 0..durée en secondes pour la tête
  de lecture d'une cue.
- **Transport d'une cue** (`cue.transport`, `CueTransport`) : déclencheurs `reset`, `play`, `pause`, `finalize`,
  `previous`, `next` ; `playing` (`Boolean`), `state` (`AnimationState`), `position` (`Seconds`), `length`, `remainingTime`,
  `timeBeforePlay`, `timeBase`. Ses réglages de lecture (`cue.parameters`, `CuePlayParameters`) : `launchMode`
  (`AnimationLaunchMode` : 0 Manual, 1 Restart With Activation, 2 Restart With Intensity, 3 Play With Intensity),
  `resetEvent`, `automateTransport`, `in`, `out`, `targetLength`, `speed` (`SpeedFactor`, 0 accepté), `reverseSpeed`,
  `playMode`, `looping`, `offset`, `syncToTempo`.
- **Une horloge extérieure pour une cue** (mesuré, 23/11/2026) : une cue laissée **en lecture à vitesse 0** suit la position
  qu'un lien écrit dans `transport.position`, et sa fonction y est évaluée à chaque image (FunctionCue de 4 s, LinearRamp :
  OSC 0,25 -> 1 s -> valeur 0,25 ; 0,75 -> 3 s -> 0,75). En avant, en boucle (jamais arrêtée en atteignant sa fin), Launch
  Mode Manual (une activation ne la relance pas) : un autre programme peut être l'horloge (pause, relance, aller-retour à lui).
- Piège Git Bash pour tester depuis un shell : un argument qui commence par `/` (`/a/b/c`) devient un chemin Windows
  (`C:/Program Files/Git/a/b/c`) avant d'arriver à Python : `MSYS_NO_PATHCONV=1`.
- **Types de valeur vers les réglages** (mesuré R15, 24/11/2026, messages envoyés de l'extérieur) : `oscReal` ->
  `Percentage` et `oscInteger` 1 / 0 -> `Boolean` marchent tels quels.
- **Un lien OSC vers un `Trigger` ne déclenche rien tout seul** : ni un message sans valeur (`oscVoid`), ni un `oscInteger`
  1 tenu 300 ms puis 0 (le `Trigger` d'un `Parameter(Trigger)`, dont la chaîne `SetConstantLinkModifier` marche quand on le
  déclenche par `value.trig()`). Mettre un **`TrigLinkModifier`** sur la cible du lien (aucun réglage) : chaque message
  `oscVoid` le déclenche alors (à chaque fois, pas seulement le premier), et une impulsion `oscInteger` 1 / 0 aussi.
- **Un lien OSC n'écrit que quand un message arrive** (mesuré R15, 24/11/2026) : une valeur écrite par script après un
  message (un `Boolean` remis à `False`, un `Percentage` changé) est toujours là une seconde plus tard ; le même message
  renvoyé écrit de nouveau (un `oscInteger` 1 remet le `Boolean` à `True`). Un script peut donc remettre à `False` une case
  qu'un lien OSC a cochée (une prise de déclenchement). Un message `oscVoid` à travers `TrigLinkModifier` +
  `SetConstantLinkModifier` (`True`) sur une cible `Boolean` la coche aussi à chaque message.
- **Sources de lien d'appareil qui existent** (chaînes de `api-Oil.dll` / `api-Smode.dll`) : `SinglePrecisionDeviceLinkSource`,
  `ValueAndSpeedDeviceLinkSource`, `AVDeviceLinkSource` ; aucune source faite pour les événements.
- **Modifiers de lien qui existent** (mêmes chaînes) : `Absolute`, `Clamp`, `Derivative` (`gain`, `bypassModifierAboveDelta`),
  `Disable`, `Divide`, `Dynamic`, `Enable`, `Floor`, `Function`, `Inertia`, `Invert`, `Maximum`, `Minimum`, `Modulo`,
  `Multiply`, `NumberBased`, `Offset`, `Power`, `Remap`, `SetConstant`, `Smooth`, `ToPercentage`, `ToString`, `Toggle`,
  `Trig` (+ `LinkModifier`). Lister les variables d'un objet : `getNumVariables()` / `getVariableName(i)` / `getVariable(i)`.
- **Coût de la réception** (mesuré R15, 24/11/2026, projet déjà à ~50 images/s et 145 % de charge) : environ 1000 messages
  OSC par seconde qu'aucun lien n'écoute (bundles de ~45 messages, ~90 par seconde) l'ont fait passer de ~50,4-51,3 à
  ~47 images/s ; moitié moins de bundles, ~48,3. SMODE lit chaque message reçu : ne lui envoyer que ce qu'il utilise.
- **Lire la cadence par script** : `engine.status.frame` (`FrameInformation`) : `number` (compteur d'images), `time`,
  `deltaTime`, `rate` (`FramePerSecond`) ; deux lectures de `number` à quelques secondes d'écart donnent la vraie cadence.
  `engine.status` : `cpuConsumption`, `gpuConsumption`, `consumption` (`UnboundedPercentage`, 1.0 = le budget d'une image),
  `systemRamUsage`, `currentProjectPath`. `lastReceivedMessage` de l'appareil OSC n'a pas montré les messages qu'aucun
  lien n'écoute (il gardait le dernier message relié).

**Un lien neuf ne transmet qu'un changement** (constaté le 01/01/2027). Un `Parameter(Percentage)` créé par script avec une valeur, relié à une variable cible, n'écrit pas cette valeur dans la cible ; et un message OSC portant la même valeur ne change alors rien non plus. Pour qu'un message unique arrive, créer le Parameter légèrement à côté de la valeur à venir (0,002 suffit).

## Sortie OSC : SMODE envoie des valeurs tout seul (R15, 24/11/2026)

- **`OscPacketSender`** (un outil, « Osc Packet Sender » de SMODE, lu sur un fait à la main dans les outils d'une Compo) :
  envoie un message OSC à l'adresse distante d'un appareil OSC, sans script. Ses variables : `device`
  (`OscDeviceSelector` : `deviceName` = le nom de l'appareil dans SMODE, `factory` `"Remote Osc Control"`, `address`),
  `address` (`String`, le chemin OSC), `type` (`OscValueType` : 0 void, 1 entier, 2 texte, 3 réel, 4 blob, 5 couleur),
  les valeurs `integerValue`, `realValue`, `stringValue`, `colorValue` (`HsvColor`), `blobContent`, `additionalValues`
  (`OwnedVector(OscMessageValue)` : d'autres arguments), `send` (`ConditionalTrigger` : `trig`, `condition`
  (`TriggerCondition`, 1 = « On Change » : envoyé à chaque changement de la valeur), `sendAtActivation`), `runOnServer`.
- Il envoie à l'adresse distante de l'appareil : un appareil affiché `127.0.0.1:6000<->127.0.0.1:5000` reçoit sur 6000
  et envoie vers 5000. Relier une valeur de SMODE à la valeur de l'envoyeur (un lien, pas de script) l'envoie à chaque
  changement : un programme hors de SMODE l'apprend sans rien demander (le nombre de particules d'un émetteur,
  `particlesCount`). **Mesuré, construit par script (R15, 24/11/2026)** : un `OscPacketSender` ajouté aux `tools` d'une
  Compo (`device.deviceName`, `address`, `type` 1, `send.condition` 1), et dans une `LinkBank` des mêmes outils un `Link`
  dont la `source` est un `ParameterLinkSource` (`target.set(sim.emissionParameters.particlesCount)`) et la cible un
  `ParameterLinkTarget` sur `integerValue` de l'envoyeur : le nombre arrive en `/adresse <int>` au port distant de
  l'appareil, environ un message par image tant qu'il change (600 en 10 s à 60 i/s), rien quand il ne change pas. Aucun
  script ne tourne pour ça.
- **Le même `Link` (`ParameterLinkSource` -> `ParameterLinkTarget`) fait suivre une valeur par une autre, sans script**
  (mesuré R15, 24/11/2026) : `placement.orientation.x` d'un objet animé relié à `placement.orientation.x` d'un
  `PlacementGeometryModifier` : égaux à chaque lecture pendant qu'il tourne. Neuf liens de ce genre (taille, position,
  orientation x y z) remplacent une copie Python à chaque image. Un lien écrit quand sa source change : recopier une fois la
  valeur du moment en le créant.
- `SinglePrecisionDeviceLinkTarget` (une cible de lien avec `device`, `controllerIdentifier`, `lastSetValue`) existe
  aussi : un lien qui écrit vers un contrôleur d'appareil. Pas encore essayé.

## Un réglage exposé en pourcentage, animé par une cue (R15, 24/11/2026)

Lu par script sur un réglage exposé à la main dans l'interface de SMODE (la rotation X d'un objet, de 0 % = 0° à 100 % =
360°, une timeline qui la fait tourner) :

- **Le Parameter exposé** : un `Parameter(Percentage)` (`expose` = `True`, label vide) que SMODE a mis dans la **première
  `ParameterBank` des outils du Show** (ce peut être une banque faite par un autre outil : le chercher par ce qu'il pilote,
  pas par sa banque). Ses variables : `activation`, `applyNow`, `editable`, `expose`, `label`, `liveStatus`, `loading`,
  `modifiers`, `preset`, `solo`, `targets`, `value`.
- **Son lien vers le réglage** : un `ParameterLinkTarget` (`target` = le réglage, ici un `Angle`) dont `modifiers[0]` est un
  `FunctionLinkModifier(Percentage, Angle)` ; sa `function` une `KeyframeFunction(Percentage, Angle)` à deux `keyframes`
  (`Keyframe(Percentage, Angle)` : `position` 0 → `key` 0, `position` 1 → `key` 6,2832, en radians). Une clé a `position`,
  `key`, `inputInterpolator`, `outputInterpolator`, `linkInterpolators`, `priority`. Faite par script, poser les
  interpolateurs (`LinearKeyframeInterpolator`) après `linkInterpolators.set(False)`, comme pour les dégradés de couleur.
- **L'animation** : une `FunctionCue(Percentage)` (label vide) d'une `AnimationBank`, sa cible la `value` du Parameter, sa
  `ParametricScalarFunction(Seconds, Percentage)` allant de 0 à 1 (`LinearRamp`, phase 0,5, période 3 s ici). Les valeurs
  du réglage restent dans le lien (0 % / 100 %), la forme et le temps dans la cue : le projet se lit bien sans script.
- **À qui appartient une variable** : une variable n'a pas de méthode « propriétaire ». `v.getFriendlyName()` donne son
  propre nom (`"Value"` pour la valeur d'un Parameter, `"X"` pour un axe de rotation), `v.sourceElements()` les éléments
  qui la visent (ici le `ParameterLinkTarget` de la cue), `v.sourcePointers()` leurs `WeakPointer`. Pour trouver le
  Parameter, parcourir les `ParameterBank` et comparer `p.value is v` (les wrappers gardent leur identité).
  `getVariableName` prend un indice (`getVariableName(i)`), pas la variable.

## Bugs UI connus

- **Fenêtre agrandie avec la barre des tâches Windows en haut (R15, 18/10/2026)** : SMODE (fenêtre JUCE sans cadre) calcule
  sa zone client comme si la barre n'existait pas (client en (0,0), 3200x2080 sur un écran 3200x2000 dont la zone de travail
  commence à y = 80) : chaque clic tombe 65-80 px à côté de ce qui est dessiné, et UI Automation annonce la barre du haut à
  y = 2 alors que la fenêtre commence à y = 67. Une fenêtre restaurée et posée à la main sur la zone de travail est juste.
  Remède hors de SMODE : un veilleur qui restaure et redimensionne la fenêtre agrandie sur la zone de travail
  ([smode-maximize-fix](https://github.com/gyomh/smode-maximize-fix)). Cause : Windows 11 avec la barre des tâches déplacée
  ailleurs qu'en bas (StartAllBack, ExplorerPatcher) et JUCE, qui ne tolère pas une barre des tâches ailleurs qu'en bas de
  l'écran ; pas un bug de SMODE en soi, toute application JUCE agrandie sur un tel bureau est touchée.
- **Liens affichés "Disconnected"** après création via l'API alors qu'ils fonctionnent réellement
  (vérifié visuellement, la donnée circule). Pas résolu par l'ordre de création. Fix constaté :
  fermer et rouvrir le projet force un rechargement complet qui corrige l'affichage — cache
  d'affichage qui ne se recalcule pas dynamiquement en session live.
- **Scale qui se réinitialise après insertion en scène** : `ShapeTextureMask.shape.placement.
  scale.size` (masques circulaires "Stretch to...") se fait recalculer automatiquement une fois
  le document entièrement installé dans la scène live (observé 2 fois, toujours vers l'équivalent
  de 500px/résolution). Fix systématique : réappliquer ces valeurs dans un bloc "POST-INSERTION
  FIXES" exécuté APRÈS `parentElement.layers.append(...)`.
- **Pas de méthode pour surcharger le libellé affiché** d'un paramètre de Script — le libellé est
  auto-dérivé du nom de variable Python (camelCase → Title Case). Aucune `.label`/
  `setFriendlyName()` dans le SDK Python pour ça ; seul levier = renommer la variable.
- **`CustomEnumeration` reste vide dans le panneau** tant que le script n'a pas été RUN
  (Ctrl+Entrée) au moins une fois après le premier Compile — le peuplement se fait dans le corps
  du script (statements), pas à la déclaration.
- **`TimelineCue` (mainAnimation) construite hors-arbre puis insérée d'un coup : layers absents
  du panneau Timeline**, alors que la lecture fonctionne réellement (donnée correcte, juste l'UI
  qui ne se synchronise pas). Même famille que le bug `ContentMap.target` (ligne ~188) : Smode ne
  notifie pas toujours l'UI pour un objet construit pendant que son conteneur est encore hors de
  l'arbre du document ouvert. Fix confirmé : insérer la `Compo` dans la scène (`parentElement.
  layers.append(compoLayer)`) **avant** de créer le `TimelineCue`/appeler `.createBlock()`, pas
  après — reproduit le comportement d'un pilotage pas-à-pas en session live, où la Compo est déjà
  dans l'arbre au moment où la timeline se construit.

## Instabilités observées

Deux crashs complets de Smode rencontrés en construisant cette référence :
1. `Oil.docMe()` appelé juste après avoir manipulé un objet fraîchement extrait d'un vecteur
   post-append → corrélé à un crash, pas confirmé comme cause unique.
2. Re-fetch d'un objet juste après `append()` puis accès à une sous-propriété (`.placement`) →
   `Access violation - no RTTI data!`, puis crash complet à la requête suivante.

Aucun des deux n'est arrivé en respectant la [règle d'or](#règle-dor--configurer-avant-dajouter-jamais-après)
(tout configurer avant, jamais retoucher après). À ce stade, c'est la meilleure protection connue.

Deux autres crashs complets (R15, 06/10/2026), tous deux dus à du **sondage d'énumérations internes** :
3. `Oil.createObject('ActivationState')` suivi d'un `dir()` sur une variable `ActivationState`.
4. Une boucle `.set(0..4)` sur `ReferenceGeometryLayerUser().referencer.address.location` (créée à neuf).
Règle : ne jamais tester des valeurs d'une énumération inconnue. Lire la valeur d'un objet existant
(`.get()`), puis re-poser **cette** valeur ou une valeur connue (ex. `location.set(1)`).

Un cinquième crash (R15, 08/10/2026), provoqué via le pont MCP :
5. Un `PythonScriptTool` en Launch Mode « At Every Update » ajouté dans `masterScene.tools`, puis retiré avec
   `tools.removeAt(i)` dans l'appel suivant → `ACCESS_VIOLATION` dans `juce.dll`. Le pont tourne lui-même dans
   `masterScene.tools`, pendant la boucle d'exécution des Scripts.
Règle : passer le Script en Manual (`launchMode.set(0)`) dans un appel, ne le retirer que dans un appel suivant
(retirer des Scripts en Manual n'a jamais posé de problème).
Même crash, de façon indirecte (R15, 19/11/2026) : un Script qui retire un `TextureLayer` dont la `Compo` contient, dans
ses `tools`, un Script At Every Update (un plugin qui vit dans sa propre Compo) a planté SMODE de la même façon. Avant de
retirer un élément, chercher les Scripts qu'il contient (ses `tools`, ceux de sa `Compo`, ses calques, récursivement), les
passer en Manual, et retirer l'élément quelques images plus tard (vérifié : plus de crash).
Autre variante (R15, 21/11/2026) : un Script passé en Manual, et **dans la même image** les objets qu'il avait construits
retirés de sa Compo (un `IsfFileTextureModifier` de `modifiers`, puis un `LinkBank` avec un `AudioSpectrumLinkSource`, un
`ParameterBank` et un `TempoTool` de `tools`) → `ACCESS_VIOLATION` dans `api-Oil.dll` ~230 ms plus tard, sur un thread du
pool de travail d'Oil (aucun Python sur sa pile), à la 3e suppression (les deux premières passaient). Cause exacte non
prouvée. Mesure prise : lire tout de suite, retirer ces objets quelques images APRÈS le retrait du Script (à vérifier).

Un sixième crash (R15, 11/10/2026), via le pont MCP :
6. Une boucle sur les `globals()` du pont appelant `getOilClassName()` sur chaque valeur → `ACCESS_VIOLATION`
   dans `api-Oil.dll`. Parmi les variables laissées par des appels précédents figuraient des wrappers
   d'`ElementTrack` / `ElementTrackBlock` détruits entre-temps par `timeline.elementTracks.clear()` : un wrapper
   Python ne garde pas son objet Oil en vie, il pend.
Règle : ne jamais toucher un wrapper dont l'objet a pu être détruit (vecteur/map vidé, élément retiré) ; dans le
pont, travailler dans des fonctions (variables locales) et `del` les variables de module, ne jamais parcourir
`globals()`.

Un huitième crash (R15, 13/11/2026), via le pont MCP :
8. `dv["Video Input"].set(Oil.createObject("VideoFileTextureGenerator"))` sur une entrée image ISF qui contenait un
   `VideoInputTextureGenerator` lié à une source NDI injoignable. Le même appel avait marché une fois quelques minutes avant ;
   la seconde fois (après recréation du modifier), Smode n'a plus répondu puis s'est fermé. 14 minutes de travail perdues
   (dernière sauvegarde). Règle : ne pas remplacer par script l'objet d'une entrée image d'un shader en direct pour tester quelque
   chose ; changer des valeurs, ou passer par la réinstallation prévue.

Un neuvième crash (R15, 20/11/2026), via le pont MCP :
9. Lire, depuis le pont, les wrappers Oil qu'un autre Script garde dans son propre état (un dict de module
   `{"obj": calque, ...}` partagé par un global) : `el["obj"]`, puis sa `Compo`, `.layers` et des comparaisons `is`.
   L'appel a échoué et Smode a redémarré quelques secondes après. Le cache d'un Script peut garder des wrappers d'objets
   retirés depuis (voir le crash 6), et le pont tourne pendant les mises à jour de ce Script. Règle : ne jamais parcourir
   depuis le pont les objets Oil mis en cache par un autre Script ; interroger ce Script (son propre endpoint, son journal)
   ou lire directement l'arbre du projet. Un Script dont le `sourceCode` a été remplacé sans que le document soit
   enregistré revient avec son ancien code après le crash.

Un dixième crash (R15, 22/11/2026), via le pont MCP :
10. Retirer d'un coup (`compo.tools.removeAt(i)`) une `ParameterBank` de 36 Parameters dont 4 avaient encore des
   `targets` vers les variables d'un Script supprimé une minute avant (« Target <Disconnected> has no value » dans le
   journal) → `ACCESS_VIOLATION` (`rip` = 0) ~0,5 s plus tard dans le **fil de l'interface** (pile : `gui-Oil.dll`,
   `gui-Smode.dll`, `api-Oil.dll`, `juce.dll`, aucun Python). Le journal et le fichier de plantage sont dans
   `%APPDATA%\Smode Compose\logs` et `\dumps` (le module `minidump` de Python lit la pile à l'adresse `rsp` du journal).
   Règle : ne pas retirer par le pont des objets du projet ouvert ; un plugin qui retire sa banque vide d'abord les
   `targets`, puis retire la banque quelques images plus tard (ordre de TV Glitch : les liens d'abord).

Un onzième crash (R15, 22/11/2026), dans un Script de plugin :
11. Un Script reconstruit a repris (par son nom) une `ParameterBank` qu'un autre code retirait quelques images plus
   tard, et a continué d'écrire `p.value.set(...)` dans ses Parameters → `ACCESS_VIOLATION` dans `juce.dll`
   (pile : `python312.dll`, `Python.dll`, `api-Oil.dll`). Même famille que le crash 6 : un wrapper ne garde pas son objet
   en vie. Règle pour un Script qui garde des wrappers d'une image à l'autre : vérifier à chaque image, AVANT de les
   utiliser, qu'ils sont encore là (par identité : `any(tools[i] is bank ...)`, ids des `bank.parameters`) ; sinon les
   oublier sans les toucher. Ne jamais reprendre un objet qu'un autre code est en train de retirer (le renommer au départ).

Un douzième crash (R15, 01/12/2026), deux fois, dans le Script d'un plugin :
12. Un Script de particules gardait son `ParticlesGeometryGenerator` (et le transport d'un champ) dans une `lambda`
    exécutée quelques images plus tard (pour démarrer le lecteur). SMODE les avait détruits entre-temps (une Compo
    rebranchée sur l'entrée d'un plugin, reconstruite deux fois de suite) → `ACCESS_VIOLATION` dans `Python.dll`
    ~0,2 s après la construction. Règle, appels différés compris : garder des noms, des ids ou des numéros d'image,
    jamais un objet Oil ; le retrouver dans l'arbre au moment de l'appel.

**Trouver la ligne Python d'un crash.** Le journal de SMODE dit seulement `ACCESS_VIOLATION` dans `Python.dll`. Armer
le `faulthandler` de Python une fois par session de SMODE (ici par le pont MCP), puis reproduire :
```python
import faulthandler, sys
sys._fault_file = open(r"C:/temp/smode_fault.txt", "w")   # doit rester ouvert
faulthandler.enable(file=sys._fault_file, all_threads=True)
```
Au crash, le fichier reçoit la pile Python de chaque thread : le bloc `Current thread` donne le fichier et la ligne
(vérifié sur le crash ci-dessus).

**Un lecteur lancé alors que rien ne montre sa Compo** (R15, 01/12/2026) : un système de particules dans un
`SharedElement` que rien ne référence encore (deck vide d'un mixeur vidéo) peut garder son lecteur `ready` après
`play.trig()`. Redéclencher jusqu'à voir `transport.playing` vrai, et donner au lecteur
`parameters.launchMode.set(1)`.

Après un plantage, Smode peut **rouvrir une vieille sauvegarde** : les sauvegardes automatiques sont dans
`Documents\Smode Files\<projet>.project\.versions` (toutes les 5 min) ; une recherche de texte dans
le fichier (`IconFleche`, nom d'un objet) dit laquelle contient le travail voulu.

## Un Uniform masqué construit par script : cadre et disque (01/12/2026)

- **Taille d'un générateur** : `gen.resolution` est une `InheritableImageResolution`. Neuve, son `preset` vaut 41
  (héritée). Pour une taille propre : `res.preset.set(40)`, `res.linked.set(False)`, puis `res.width` / `res.height`.
  Un `UniformTextureGenerator` de 351 x 351 dans un TextureLayer (facteur d'échelle 1) est dessiné en 351 x 351 pixels
  dans sa Compo.
- **Cadre (contour d'un carré)** : un `MaskTextureModifier` dans `gen.modifiers`, avec un `PlacementTextureMask` dont
  `inverse` vaut True. Son `placement.scale` est déjà un `ScaleFactorPlacement2dScale` : un facteur f laisse un bord de
  (1 - f) / 2 du côté de chaque côté. Les `masks` d'un `MaskTextureModifier` neuf sont vides.
- **Disque** : un `ShapeTextureMask` ; sa `shape` est déjà un `CircleShapeGenerator` avec un `SizePlacement2dScale`
  (`shape.placement.scale.size`, 1.0 x 1.0 = tout le générateur). À 1.0 le disque est coupé par les bords et ne fait pas
  un vrai cercle : mettre 0.95. SMODE remet cette forme neuve à 500 px une image ou deux après son entrée dans le projet
  (10.0 = 1000 % dans un Solid de 50 px) : réécrire la taille 2 et 8 images plus tard. Une fois écrite là, changer la
  résolution du Solid garde le pourcentage.
- La résolution du rasterizer d'une Compo neuve est héritée aussi (`preset` 41).
- Tout cela se construit et se relit sur un TextureLayer détaché (jamais ajouté au projet).
- **L'opacité d'un calque dans une Compo transparente ne change que son alpha** (les couleurs restent à pleine
  intensité, alpha non prémultiplié). Un shader ISF qui lit cette Compo et ne garde que `.rgb` ne montre aucun fondu
  avant que l'opacité atteigne 0 : multiplier par l'alpha (`c.rgb * c.a`) pour la poser sur du noir.

## Une caméra qui suit un objet par des liens (R15, 01/12/2026)

- Trois `Link` (`ParameterLinkSource` -> `ParameterLinkTarget`) du `placement.position.x / y / z` d'un objet vers
  `camera.placement.target.x / y / z` (`TargetOrientationDistance3dPlacement`) : la caméra vise l'objet quelle que soit
  la façon dont il bouge, sans script. Recopier la valeur une fois à la création du lien. Un objet dans des groupes 3D
  déplacés n'a aucune variable donnant sa place dans la Compo (relier plutôt le groupe lui-même).
- Le `placement.orientation.z` (`Angle`) de la caméra est son roulis.
- Un cadre au bord identique en pixels sur les quatre côtés, avec un `PlacementTextureMask` inversé : `scaleFactor` du
  masque non lié, width = 1 - 2e / L et height = 1 - 2e / H.

## Modifier Transform 2D, et chemins dans un matériau (R15, 01/12/2026)

- Un `Transform2dTextureModifier` neuf a ses `wrapModes` sur `repeat` (`wrapModes.link` = all, `top` / `bottom` /
  `left` / `right`, `FrameWrapMode` : 0 transparent, 1 black, 2 white, 3 repeat, 4 mirroredRepeat, 5 edge,
  6 blurredEdge). Sur une texture uniforme, la déplacer, la réduire ou la tourner ne change alors rien de visible :
  mettre transparent.
- Son `frame.scale.scaleFactor` à exactement 0 montre l'image à sa taille entière : écrire 0.0001 à la place.
- Valeurs dans un renderer de matériau, atteignables par un lien (OSC ou autre) : couleur d'un canal PBR
  `<canal>.color` (`Uniform3dColorizer`), un générateur par UV `<canal>.layer.<réglage>`, en triplanar
  `<canal>.texture.textures.texture.<réglage>`, ses modifiers `...modifiers.<i>.<réglage>`, `autoIlluminate`,
  `normalLevel` ; renderer Surface `components.0.map.color`, `components.<i>.level`. Un objet montrant un matériau de
  banque a un `ReferenceGeometryLayerUser` : passer par `referencer.address.target`.
- Un masque de forme : `masks.<i>.shape.placement.position.x`, `...scale.size.width`, `...rotation`.

## Entrées image d'un shader ISF : ce qui s'affiche et ce qui échoue (R15, 05/12/2026)

Mesuré sur un `IsfFileTextureGenerator` à une entrée `image`, en écrivant par script le pointeur de `dynamicVariables`, puis en
lisant le journal et en capturant la sortie Spout après chaque changement.

| Écrit dans l'entrée image | Résultat |
|---|---|
| `ImageFileTextureGenerator`, `UniformTextureGenerator` | s'affiche |
| une `Compo` contenant **son propre** calque avec un générateur ISF | s'affiche et s'anime |
| `ReferenceTextureGenerator` vers un générateur ISF partagé | noir, `Error: Class without shader source: UniformTextureGenerator` à chaque image |
| un `IsfFileTextureGenerator` posé directement | aucune erreur, mais la sortie montre le générateur d'entrée : les réglages du shader ne font rien |
| une `Compo` contenant un `ReferenceTextureGenerator` vers ce générateur partagé | aucune erreur, l'entrée est lue noire |
| rien (`pointer.reset()`) | `Missing type inline for variable ...` une fois, le shader ne dessine rien |

- **`liveStatus` reste `success` dans tous ces cas** : seul le journal (`%APPDATA%\Smode Compose\logs`) dit ce qui ne va pas.
- **L'absence d'erreur n'est pas une réussite** : vérifier l'image, et qu'un réglage changé la change.
- Pour nourrir un shader avec une image faite par d'autres calques, la voie habituelle est un **modifier ISF** (`inputImage`) posé
  sur ce calque.
- `generator.file.reload` est un `Trigger` : appeler `.trig()` (il n'est pas appelable).
- `dynamicVariables` peut contenir une entrée de transport (`StandalonePlayableCueTransport`) sans `friendlyName` ni `get()` :
  utiliser `getFriendlyName()` et protéger `get()`.
- Sur un `TextureLayer`, `layer.modifiers` et `layer.generator.modifiers` sont **le même vecteur** : parcourir les deux
  liste chaque modifier deux fois.
- `getUniqueIdentifier()` lève un `TypeError` depuis Python (pas de conversion pour `juce::Uuid`) : comparer les objets
  avec `is`.

## Modifiers et masques de géométrie sur un générateur, players autonomes des bruits (R15, 12/12/2026)

Vérifié sur des objets jetables (création, réglages, ajout), puis sur une composition vivante (tous les statuts en succès,
60 FPS tenus).

- **Où ils vivent.** Le `generator.modifiers` d'un `GeometryLayer` (OwnedVector de modifiers de géométrie) les contient, sur n'importe
  quel générateur (`GridPointsGeometryGenerator`, `HelixGeometryGenerator`, une primitive...). Chacun a `activation`, `label`,
  `intensity` et `masks` (`OwnedVector(GeometryMask)`). `ActivationState.set(False)` se relit `2`. Mettre un identifiant dans le
  label (`"Displace [abc123]"`) est une façon simple de retrouver un modifier.
- **Classes.** Oil ne liste aucune classe : les noms ci-dessous ont été trouvés avec `Oil.createObject(nom)` dans un `try/except`. Les 33
  `*GeometryModifier` trouvés : Transform3d, Boxify, Demultiply, Displace, PositionNoise, Quantize, SetPosition, Spherify,
  TransformTriangles (le menu « Distort »), Colorize, ColorizeFunction, ColorizeTextureLayer, Opacity, PointAttributes, Scale,
  ScaleFunction, Rotate, Placement, UVTransform, UVCameraMapping, UVMapping, Repeat, Instantiate, Mirror, Group, RandomPoints,
  EmitParticles, Compute, MotionLines, ExtrudeShape, SolidifyPath, Triangulate, ConnectPoints. Leurs réglages simples sortent d'un
  parcours de `getVariableName` sur un objet neuf (un Displace : `intensity`, `normalsSmoothing`, `distance` ; sa map est un objet
  imbriqué).
- **Connect Points sur un générateur de points, dans un seul calque.** Un `ConnectPointsGeometryModifier` dans les `modifiers` d'une
  grille (défauts : `operatorMode` 0 = remplacer, `distance` 0..0.1, `maximumLinesCount` 1e6, `segments` 1) et, comme renderer du
  calque, un `GroupGeometryLayerUser` contenant un `SimplePointsGeometryRenderer` et un `ThickLinesGeometryRenderer` : les points et
  le réseau s'affichent ensemble. Une grille par défaut fait taille 1, précision 10 (écart 0.1, 11 points par côté) : une distance
  max de 0.12 relie les voisins sur les axes, 0.15 aussi les diagonales de face (0.1414). `distance` est un
  `Interval(PositiveMeters)` : début <= fin, chaque borne bridée par l'autre, donc la fin d'abord quand on monte les deux.
- **Masques de géométrie.** 16 classes `*GeometryMask` : Random, Linear, Sphere, Cylinder, Box, Depth, Normal, Fresnel, Noise, Color,
  TextureCoordinate (son choix `coordinate` fait les quatre entrées du menu Horizontal / Vertical / Angle / Radius Texture
  Coordinate), Age, Group, Velocity, Function, TextureLayer. Le « Noise 2d » du menu n'est pas une classe : c'est un
  `TextureLayerGeometryMask` (`generator` : un générateur de texture, `horizontal` / `vertical` : des masques de géométrie) avec une
  texture de bruit. Tous ont `blendingMode`, `opacity`, `inverse`. Ajout par `modifier.masks.append(masque)`.
- **`NoiseGeometryMask`.** `noise` (un `ProcessedNoiseFunction`) : `scale.x/y/z/linked` (1, 1, 1, True), `anchor.x/y/z` (0.5),
  `seed.value` et `seed.incrementAtActivation`, `fractalize` 1, `octaves` 1, `frequencyMultiplier` 0.5, `absolute` False,
  `brightness`, `contrast`, `gamma` 0. `noise.function` est un objet `PerlinNoiseFunction` ; lui assigner
  `Oil.createObject("SimplexNoiseFunction")` le remplace (seules ces deux classes trouvées).
- **Le player autonome d'un bruit.** `NoiseGeometryMask`, `NoiseTextureGenerator`, `NoiseTextureMask` et
  `WhiteNoiseTextureGenerator` ont un `transport` (`StandalonePlayableCueTransport` : triggers `reset`, `play`, `pause`,
  `finalize`, `previous`, `next` ; `playing`, `state`, `position`, `length` ; `player`, un `OwnedPointer(StandalonePlayer)`).
  **Fait par script, `player` vaut None et le bruit reste figé.** Un bruit fait à la main a un `StandalonePlayer` avec
  `parameters.launchMode` 1 (redémarre à l'activation), `speed` (`SpeedFactor`) 1.0, `looping` True, `playMode` 0. Lui en donner un
  (`pl = Oil.createObject("StandalonePlayer")`, `pl.parameters.launchMode.set(1)`, `transport.player = pl`) et envoyer `play` quelques
  images plus tard (un trig dans la même image est perdu) ; `pause.trig()` met en pause. La vitesse est une variable ordinaire : un
  lien OSC peut la piloter, depuis un modifier `masks.<i>.transport.player.parameters.speed`.

## Les points d'une courbe, et le rectangle d'un masque Placement (R15, 12/12/2026)

- **Les points d'un générateur de courbe ne se relisent pas.** `generator.positions` est un `Vector3Buffer` : pas de taille, pas
  d'indexation, aucune méthode qui rende ses valeurs, et il vaut `None` sur un générateur détaché. Un programme qui a besoin du
  chemin d'une courbe doit le recalculer à partir des réglages du générateur.
- **`PlacementTextureMask`.** Son `placement` est un `Parametric2dPlacement` : `position.x` / `.y`, et un `scale` de classe
  `ScaleFactorPlacement2dScale` avec `scaleFactor.width` / `.height`. `scaleFactor` est `linked` par défaut, les deux se suivent
  donc : mettre `scaleFactor.linked` à False avant d'écrire une largeur et une hauteur indépendantes.

## Masquer un calque 3D, et un Link qui suit un point déplacé par OSC (R15, 16/12/2026)

Constaté sur une composition en cours, la sortie vérifiée image par image.

- **Le renderer désactivé d'un `GeometryLayer` est quand même dessiné.** Vu avec un `SurfaceGeometryRenderer` :
  `layer.renderer.activation.set(False)` se relit inactif (`get()` vaut 2) et l'objet reste à l'image. Ce qui le masque,
  c'est `layer.renderer.opacity.set(0.0)` ; les particules nées sur une Reference à son générateur continuent d'être émises.
- **Un `NullLayer` a une place et pas de géométrie**, il ne peut donc pas servir de surface d'émission. Sa position peut
  quand même piloter quelque chose : un lien OSC écrit `null.placement.position.x|y|z`, et un `Link` dont la
  `ParameterLinkSource` lit ces mêmes variables les recopie dans le `PointPositionSampler.placement.position` d'une
  simulation de particules. Le second lien suit le premier : les particules naissent à l'endroit du Null pendant qu'il bouge.
- **L'échelle d'un placement 2D n'a pas de facteur uniforme.** `ScaleFactorPlacement2dScale` ne contient que
  `scaleFactor.width`, `.height` et `.linked` : une « échelle » unique doit multiplier largeur et hauteur.

## Des courbes dans le plan XY, une marche d'âge sur une force de particules, ce qu'un pont retient (R15, 16/12/2026)

- **Les générateurs de courbes sont dessinés dans le plan XY.** `RectangleGeometryGenerator` et `CircleGeometryGenerator`
  font face à la caméra sans rotation ; 90° sur X les couche (XZ). Le maillage `PlaneGeometryGenerator` fait l'inverse (il
  naît dans XZ). Un programme qui calcule lui-même le chemin d'une courbe doit prendre le même plan.
- **Une force de particules n'a pas de filtre de groupe, elle a des `masks`.** `GravityField`, `TurbulenceField`,
  `VortexField`, `AttractorField` et `FrictionField` acceptent des masques de géométrie (`GroupGeometryMask` est un groupe
  de masques, pas un groupe de particules). Pour qu'une force agisse à partir d'un âge : un `FunctionGeometryMask` dont le
  `mask` (un `TextureCoordinateGeometryMask` par défaut) est remplacé par un `AgeGeometryMask`, `function.shape` un
  `SquareFunctionShape`, et dans `function.parameters` : minimum 0, maximum 1, **period = 2 x âge** (un `Percentage` qui
  accepte plus de 1), phase 0.5, wrapMode 0 (clamp). Pour une limite haute, un second avec `inverse` True et
  `blendingMode` 2 (multiplier). SMODE le compile dans le shader de mise à jour des particules.
- **Le pont MCP retient ce que tu lis.** Son code s'exécute dans un espace de noms unique et persistant : une variable qui
  tient un élément le référence encore après l'appel. Supprimer ensuite un tel élément a fait planter SMODE (violation
  d'accès dans son interface ; cause probable, non prouvée). Lire dans une fonction qui ne renvoie que du texte.
- **Retirer un élément depuis un script peut planter l'interface de SMODE** (vu deux fois, 16/12 et 18/12/2026, même pile :
  appel à une adresse nulle dans `gui-Oil.dll` / `gui-Smode.dll`, aucun Python sur le fil fautif) : une fois après la
  suppression d'un Null, une fois juste après le déplacement de modifiers de texture (copie à la nouvelle place puis
  `removeAt` de l'original). Cause non établie. Enregistrer avant de réorganiser ou de supprimer depuis un script.

## Une courbe écrite par script, un générateur ISF à beaucoup d'entrées et de couleurs, ce que coûte un lien OSC (R15, 23/12/2026)

Observé sur une composition ouverte, la sortie et le nombre d'images par seconde vérifiés.

- **Un `FunctionSplineGeometryGenerator` prend ses points d'une fonction de keys.** `generator.function` est une
  `KeyframeFunction(Percentage, Position3d)` : chaque key est un `Keyframe(Percentage, Position3d)` avec `position` (0..1),
  `key.x` / `.y` / `.z`, `linkInterpolators` à False et un `LinearKeyframeInterpolator` en `inputInterpolator` et
  `outputInterpolator`. Créer la fonction avec `Oil.createObject`, ajouter les keys, puis `gen.function = fn` : la nouvelle
  remplace l'ancienne, rien à retirer. 512 keys se construisent en 45 ms environ. Pour une courbe fermée, écrire une key de plus
  que de points (la dernière égale à la première, positions i / n), `closed` à True et `precision` = le nombre de points.
  Écrire le `key.x` d'une key d'une fonction vivante met la courbe à jour tout de suite.
- **Réécrire les keys 30 fois par seconde est beaucoup trop.** Un lien OSC par variable de key (32 keys x 2 axes à 30 Hz) a
  fait passer la sortie de 60 à 33 images par seconde ; 128 keys à 60 Hz ont rendu SMODE inerte pendant des dizaines de
  minutes (environ 2,6 cœurs occupés, le pont MCP et le port du Script sans réponse), même après l'arrêt de l'émetteur. Ne pas
  bouger les keys d'une courbe à chaque image.
- **Ce que coûte un message OSC croît avec le nombre de liens OSC du projet.** Mesuré avec 48 liens sur un générateur ISF :
  1440 messages par seconde coûtent 3 % des images ; 2900 par seconde laissent 19 images par seconde ; 144 liens avec environ
  1700 messages par seconde ont figé SMODE plusieurs minutes (revenu en trois minutes environ une fois l'émetteur arrêté). Règle
  qui a tenu : messages par seconde x nombre de liens, sous 50 000 environ. Un bundle OSC (plusieurs messages dans un
  datagramme) est accepté.
- **`DisplaceGeometryModifier` ne déplace pas une courbe.** Avec un `FunctionGeometryMask` (n'importe quelle coordonnée), un
  `CircleGeometryGenerator` est resté tel quel : une courbe ne lui donne pas de normales utilisables. Un
  `Transform3dGeometryModifier` (`translation.z`) avec un `FunctionGeometryMask` déplace bien les points d'une courbe
  fonction, point par point, et la `function.parameters.phase` du masque change le motif : modifiers et masques sont compilés
  dans le vertex shader (le journal montre `ApplyTextureMaskVertexModifier<modifier = ..., mask = CompositeGeometryMask<...>>`),
  les animer ne coûte rien. `FunctionGeometryMask.mask.coordinate` est une énumération : 0 horizontal, 1 vertical, 2 angle,
  3 radius, 4 x, 5 y, 6 z.
- **Côtés liés (`FrameSidesLink`) : une écriture sur un côté va aux côtés auxquels il est lié.** Le `feather` du `RadialTextureMask` a `top`,
  `bottom`, `left`, `right` et `link` (0 none, 1 leftRight, 2 topBottom, 3 leftRightAndTopBottom, 4 all, par défaut). Mesuré sur un objet jetable :
  en `all`, `feather.top.set(0.6)` donnait 0.6 sur les quatre ; puis `left.set(0.3)` donnait 0.3 sur les quatre ; en `leftRightAndTopBottom` les
  paires se suivent ; `none` n'écrit qu'un côté. Changer `link` lui-même ne change pas les valeurs. Écrire donc les quatre côtés l'un après l'autre avec
  d'anciennes valeurs (0.61, 0, 0, 0) finit à 0 partout en `all` : la dernière écriture gagne. `ellipse.size.linked` fait pareil pour `width` / `height`
  (width = 500 donne height = 500). Un outil qui garde chaque côté à part doit les garder comme SMODE les lie. (24/12/2026)
- **Pas de `%` sur un entier négatif dans un shader ISF.** GLSL laisse `int % int` indéfini quand un opérande est négatif : `((i % n) + n) % n` pour
  boucler un indice (`i = -1`) donnait une valeur fausse sur le GPU, et les points autour du départ d'une courbe fermée (voisin = indice -1) avaient
  une mauvaise tangente, donc un pic à la couture (les normales des premiers échantillons tournées de 30 à 60 degrés ; reproduit hors SMODE avec
  moderngl, disparu avec `i - n * int(floor(float(i) / float(n)))`). Un générateur dont le calque n'est pas actif (pas dans le Show) garde son
  ancien `fragmentShader` après `file.reload.trig()` ; il est relu quand il redevient actif. (24/12/2026)
- **Un générateur ISF garde la source qu'il a lue, même quand son fichier change, et même pour un NOUVEAU générateur sur le même chemin.** Mesuré :
  le fichier réécrit, puis un nouvel `IsfFileTextureGenerator` sur le même chemin : son `fragmentShader` contenait encore l'ANCIENNE source (comparée
  par la longueur et par un repère dans le texte). `generator.file.reload.trig()` (le déclencheur `Reload` du `FileReference`) a relu le fichier, et tous
  les générateurs de ce fichier ont eu la nouvelle source d'un coup (la référence est partagée). Relire la source : `str(gen.fragmentShader.get())`.
  Dans un ISF, `isf_FragNormCoord` a son y VERS LE HAUT dans SMODE : un `1.0 - y` faisait sortir une courbe à l'envers (vérifié avec un F asymétrique
  dessiné en 3D et dans le shader sur la même Compo, le 2D était à l'envers). (24/12/2026)
- **Un `FunctionGeometryMask` sur une courbe : ne pas se servir de l'Angle de son masque interne par défaut.** `FunctionGeometryMask.mask`
  est un `OwnedPointer(GeometryMask)`, un `TextureCoordinateGeometryMask` par défaut (`coordinate`, `wrapMode.negative/positive`), et les
  coordonnées de texture d'une courbe sont inutilisables : avec `coordinate` = angle sur un cercle déplacé de côté par `Transform3d`, une
  moitié du cercle bougeait plus que l'autre, avec une coupure à la couture, quels que soient `repetitions` / `phase` (mesuré sur la sortie
  Spout, cercle rouge, lignes de 14 px). Horizontal et vertical donnaient les mêmes poids l'un que l'autre. **Remplacer le masque interne** :
  `mk.mask = Oil.createObject("LinearGeometryMask")` (`segment.begin` / `segment.end`, `Position3d`, par défaut (0,0,0) -> (0,1,0) : la
  valeur va de 0 en A à 1 en B, dans l'espace, projetée sur le segment) donne une onde propre le long d'un axe (A = (-1,0,0), B = (1,0,0),
  `function.parameters.repetitions` = 3, `function.parameters.phase` animée : la courbe déplacée montrait les mêmes dents sur ses arcs du haut
  et du bas, qui avançaient). La forme de la fonction se remplace aussi : `mk.function.shape = Oil.createObject("TriangleFunctionShape")`
  (classes trouvées : `LinearRampFunctionShape` (par défaut : une dent de scie, une coupure à chaque dent), `SineFunctionShape` (une rampe
  adoucie : `easeIn` / `easeOut`, toujours une dent de scie), `TriangleFunctionShape` (continue : la bonne pour une onde),
  `SquareFunctionShape`, `NoiseFunctionShape`). `function.parameters.wrapMode` (`FunctionWrapMode`) : 0 clamp (défaut), 1 repeat,
  2 mirroredRepeat ; clamp ou repeat ne changeait rien avec une phase fixe. (24/12/2026)
- **`ComputeGeometryModifier` n'a pas de variable de code** : ses variables sont les habituelles plus `tools` (un
  `OwnedVector(Tool)` vide) et `masks`. `Oil.docMe(objet)` affiche les méthodes et l'arbre des variables de la classe d'un objet
  (il veut un objet, pas un nom de classe).
- **Les entrées d'un `IsfFileTextureGenerator` sont ses `dynamicVariables`.** Elles sont vides un instant après la création du
  générateur (le shader est lu plus tard), et `getFriendlyName()` donne le nom de l'entrée avec une majuscule (`x0` devient
  `X0`). 249 entrées ont fonctionné. En écrire une par script coûte une microseconde environ. SMODE relit un fichier ISF qui
  change sur le disque, mais une liste d'entrées modifiée demande un nouveau générateur. Les erreurs de compilation sont dans
  le journal de SMODE (lignes `error C...`) et dans `LastFailedShader.sglsl`.
- **Une entrée `"TYPE": "color"` est une `HsvColor`** avec `red`, `green`, `blue` et `alpha` (droite, 0..1) : écrire les quatre,
  et un lien Parameter / ColorRamp la pilote comme toute autre couleur. Un shader dont la seconde passe lit la première : une
  cible `FLOAT` avec `WIDTH` et `HEIGHT`, sans `PERSISTENT`, fonctionne (se lit par `IMG_NORM_PIXEL` dans la passe suivante) ;
  une cible float `PERSISTENT` garde ses valeurs d'une image à l'autre (`TIMEDELTA`, `FRAMEINDEX`).
- **La sortie Spout peut rester noire alors que SMODE tourne à 60 images par seconde.** Vu après l'épisode d'inertie ci-dessus :
  le nombre d'images était normal, un calque Solid blanc ne changeait rien, et un second récepteur Spout lisait noir aussi.
  Cause non trouvée.
  Revu du 24 au 28/12/2026, sans épisode d'inertie avant : l'émetteur listé comme `SPOUT` annonçait 384 x 216 et aucun pixel,
  quels que soient les calques. Le contournement est la capture de la fenêtre (`PrintWindow(hwnd, hdc, 2)` sur la fenêtre
  « Smode », voir « Vérifier visuellement ») : un Solid blanc dans le viewer donne la zone à recadrer, qui reste la même d'une capture à l'autre.

## Splats gaussiens, phase du TempoTool, entrées de shader juste après l'ouverture (R15, 01/01/2027)

**Splats gaussiens** (plugin `GaussianSplat`) : un fichier `.ply` ou `.splat` se charge dans un `Scene3dFileGeometryGenerator`, dessiné par un `GaussianSplatGeometryRenderer`.

- Propriétés du renderer : `displaySplats`, `useHarmonics`, `harmonicsIntensity`, `useLowPass`, `lowPassIntensity`, `autoIlluminate` (0..1), `opacity`, `blendingMode`, `linesScale`, `backToFront`, `isSorted`, `useWindowSpace`.
- L'exemple fourni avec SMODE met `depthBuffer.write` à `False`.
- SMODE prévient que les splats demandent un mélange en sRGB pour être justes : réglez le gamma de la Compo sur linéaire.
- Les modifiers de géométrie agissent sur les splats. Les fichiers `.spz` ne sont pas proposés par le sélecteur de fichiers.

**`TempoTool.positionInMeasure.get()`** vaut de 0 à 1 (`toString()` l'affiche en pourcentage). Multiplié par `beatsPerMeasure`, la partie entière donne le temps en cours.

**Juste après l'ouverture d'un projet**, les `dynamicVariables` d'un modifier ISF peuvent ne pas encore exister : en chercher une par son nom lève `KeyError`. Un Script qui pose des liens sur des entrées de shader doit vérifier qu'elles sont toutes là et réessayer plus tard.

## Le lecteur d'une vidéo, et une boucle faite avec une timeline (R15, 02/01/2027)

**Le lecteur d'un fichier vidéo** (`VideoFileTextureGenerator.transport.player = Oil.createObject("StandalonePlayer")`), réglages dans `player.parameters` :

- `speed` (`SpeedFactor`, 1.0) et les points d'entrée / sortie prennent effet **pendant la lecture**.
- `in` et `out` sont des `Option(Seconds)` : pas de `set()`. Écrire `.value.set(secondes)` puis `.enabled.set(True)`. `in` est un mot réservé de Python : `getattr(parameters, "in")`.
- SMODE garde `in` <= `out` : un `in` écrit au-delà de `out` est ramené à `out`.
- `generator.transport.position` se lit et s'écrit (secondes), `transport.length` est la durée du média. Les deux valent 0 tant que le fichier n'est pas lu, un instant après son chemin.
- `generator.frameBlending` est un simple `Boolean`.

**Une boucle sans coupure avec fondu, sans aucun calcul pendant la lecture** (méthode d'« Auto Video Loop » de Vincent Le Moigne) : une Compo avec deux calques de la même vidéo, leurs lecteurs mis à `None` pour que la timeline les pilote, et un `TimelineCue` en boucle en `compo.mainAnimation`.

- `_, bloc = timeline.createBlock(calque)`, puis `bloc.footage.position.automateTransport.set(True)`, ses `in` / `out` (secondes du média), `bloc.position.set(t)` et `bloc.length.set(d)`.
- Fondu : `bloc.footage.intensity.fadeOut.enabled.set(True)`, `.value.length.set(secondes)`.
- `timeline.parameters.speed` change la vitesse de toute la boucle.
- Les blocs posés, remplacer la timeline par son clone (voir les pistes fragiles plus haut), puis `transport.play.trig()` dans un appel suivant.
- `timeline.elementTracks` est une map : `for cle in pistes: pistes[cle].blocks`.

## Le pont MCP (rappel)

Smode ne propose pas d'API officielle pour un pilotage externe. Le seul chemin est un pont
maison ([smode-mcp](https://github.com/gyomh/smode-mcp)) : un Script Smode en Launch Mode
**"At Every Update"** (pas Manual) démarre un serveur HTTP local, qui dépose les requêtes dans
une `queue.Queue()` + `threading.Event()` — le code Oil doit s'exécuter sur le thread principal
de Smode (l'exécuter directement dans le thread HTTP cause un deadlock total, confirmé via
`netstat -ano`, connexions bloquées en `CLOSE_WAIT`). `_EXEC_NAMESPACE = globals()` partagé
entre tous les appels → comportement type REPL persistant, les variables restent disponibles
d'un appel à l'autre.

**Sécurité d'un serveur HTTP lancé depuis un Script** (constaté en écrivant [smode-server-http](https://github.com/gyomh/smode-server-http)) : écouter
sur `127.0.0.1` ne suffit pas. Un navigateur ajoute l'en-tête `Origin` à toute requête inter-sites, **même vers
127.0.0.1** : un site visité peut envoyer un `POST` `application/x-www-form-urlencoded` (le format du module
HTTP de Chataigne) qui exécute du code dans Smode (CSRF). Pour tout endpoint qui exécute du code : refuser
les requêtes portant un `Origin` ou un `Host` hors liste (DNS rebinding), sauf jeton valide ; n'activer le CORS
que sur les endpoints sans exécution. Utiliser un `ThreadingHTTPServer` pour qu'une requête lente ne bloque pas
les autres. **Ne pas lire de paramètres Oil (`script.host`, `script.port`) depuis un fil secondaire** : les lire
dans le fil principal et les passer en argument au fil.

### Moniteur 70 / LED / compo d'ecran : lecons (R15, 31/10/2026)

- **Solid noir derriere la compo d'ecran** : une Compo affichee sur un ecran 3D a un fond transparent, le corps du FBX se voit a travers. Mettre un calque Solid noir opaque tout en bas.
- **Les cameras sont dans `comp.cameras`** (pas layers/tools) : `comp.cameras.append(cam)`, puis dans un appel suivant `cam.makeCurrent.trig()`.
- **Un materiau atteint via MaterialBank + `ReferenceGeometryLayerUser` peut ne pas etre applique** a un calque (la couleur ne changeait jamais). Pour un element qui doit reagir visiblement, mettre un `SurfaceGeometryRenderer` direct sur le GeometryLayer.
- **Animer `autoIlluminate` / le niveau du diffuse ne se voit pas** quand la couleur reste eclairee par l'ambiance : animer plutot la **couleur** de la texture. `UniformTextureGenerator.color` (HsvColor) se cle : `tr, kf = tc.createKeyframe(u.color, t, False)`. `createKeyframe` renvoie `(piste, cle)`.
- **Supprimer le proprietaire d'un parametre (ex. un materiau) supprime ses pistes automatiquement.** Pas d'API pour supprimer une seule piste, et `parameterTracks.clear()` fait planter Smode.
- `transport.play` / `transport.pause` sont des Triggers : `.trig()`. Apres un plantage le document sauvegarde peut etre une ancienne version : sauvegarder souvent.
- `AmbientLight` (intensity, `diffuse.color`), `PlaneGeometryGenerator` (size.width/height ; rotation x -pi/2 pour un sol).

---

## Catalogue des classes

[CLASSES.md](CLASSES.md) (en anglais) liste 94 classes avec leurs 1079 réglages simples, lus sur des objets neufs dans SMODE
R15 (chemin, classe Oil, défaut, choix des énumérations, presets disponibles) : les modifiers de texture des menus
(`...TextureModifier`), les masques de texture, les générateurs de texture, les sources de couleur 3D d'un canal PBR, les
générateurs de géométrie, `NullLayer` et `GroupShapeGenerator`. Généré par l'agent du Node Editor (tâche `catalog` :
`Oil.createObject` sur un objet jetable, variables parcourues sur deux niveaux) ; pour l'étendre, y ajouter une classe et
relancer le générateur.

## Projets liés

Scripts et outils Smode construits avec cette référence (tous sous [github.com/gyomh](https://github.com/gyomh)) :
[smode-mcp](https://github.com/gyomh/smode-mcp) (pont MCP), [smode-server-http](https://github.com/gyomh/smode-server-http),
[smode-selection-reader](https://github.com/gyomh/smode-selection-reader), [smode-ik-rig](https://github.com/gyomh/smode-ik-rig)
(IK Rig + IK Deform), [smode-clear-script-cache](https://github.com/gyomh/smode-clear-script-cache),
[smode-vizualiser](https://github.com/gyomh/smode-vizualiser), [smode-oscilloscope](https://github.com/gyomh/smode-oscilloscope),
[smode-trace-writer](https://github.com/gyomh/smode-trace-writer), [smode-light-setup](https://github.com/gyomh/smode-light-setup),
[smode-orbit-camera](https://github.com/gyomh/smode-orbit-camera), [smode-new-scene](https://github.com/gyomh/smode-new-scene),
[smode-streamdiff-ctrl](https://github.com/gyomh/smode-streamdiff-ctrl).

## Ce que coûte une recherche faite à chaque image (R15, 01/01/2027)

Mesuré dans un Script : trouver un modifier, lister sa quarantaine de `dynamicVariables` par `getFriendlyName()` et parcourir les tools d'une Compo coûtent environ **0,7 ms** quand c'est fait à chaque image. Lire 8 paramètres d'une banque et chercher cette banque coûte environ 0,2 ms. Aucun de ces objets ne peut être gardé sans risque d'une image à l'autre : pour payer moins, il faut regarder moins souvent (une image sur 3 ne se voit pas pour une valeur qui ne fait que suivre).

## Contributing

Cette référence est construite par l'usage réel, pas par lecture de doc officielle (qui
n'existe pas pour ce niveau de détail). Si vous découvrez un comportement différent, un piège
supplémentaire, ou une meilleure méthode : ouvrez une issue ou une PR avec la version de Smode
Compose testée. Merci d'indiquer si un point de cette référence est devenu obsolète suite à une
mise à jour Smode Tech.
