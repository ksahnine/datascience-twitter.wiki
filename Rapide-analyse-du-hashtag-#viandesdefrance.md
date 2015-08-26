## Période
Du 2015-08-18 13:00:00 au 2015-08-26 21:00:00

## En bref
- A l'origine, `#viandesdefrance` est une opération de communication sur les réseaux sociaux soutenue par le Gouvernement et destinée à promouvoir les filières d'élevage
- Le hashtag est détourné par d'un nombre très restreint de militants pro vegan (*GoVegan*) mais extrêmement actifs, en particulier les comptes suivants qui twittent et se retwittent mutuellement : 
  - `@MarieC_Vegan`
  - `@Inachiveg`
  - `@Fredbouba`
  - `@VeganKings`
- le graphe orienté entre les 15 comptes ayant le plus twitté et les plus influents est caricatural :<br />
[![Graphe twittos](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/graph_lvf.png)](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/graph_lvf.png)
  - d'un côté le compte de Stéphane Le Foll, Ministre de l'Agriculture
  - de l'autre le groupe de comptes pro vegan
- La contre campagne Vegan n'est évidemment pas assise sur un mouvement populaire mais a été suffisamment *bruyante* pour ruiner l'opération de communication du Ministère de l'Agriculture

## Stats
- Nb tweets : `9855`
- Nb twittos : `1890`
- Ratio : 5,2 tweets par utilisateur (c'est beaucoup...)
- Canaux les plus utilisés :
```
|-------+----------------------------|
|  Nb   | Source                     |
|-------+----------------------------|
|  4545 | Twitter Web Client         |
|  2510 | Twitter for iPhone         |
|  1796 | Twitter for Android        |
|  322  | Twitter for iPad           |
|  157  | Twitter for Windows Phone  |
|-------+----------------------------|
```
## Courbe des tweets
[![Courbe des tweets](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/hashtag_vdf.png)](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/hashtag_vdf.png)

Noter le pic brutal du 25 Août 11h00. Il suggère un *tweet storm* organisé et coordonné. On verra plus loin qu'il est initié par des comptes pro vegan.

## Les 5 photos les plus diffusées
```
|---------+-------------------------------------------------|
|  Nb occ | Photo                                           |
|---------+-------------------------------------------------|
|  82     | http://pbs.twimg.com/media/CNL6Zq_XAAENSS6.jpg  |
|  78     | http://pbs.twimg.com/media/CNPPnTqWwAAQEvf.jpg  |
|  75     | http://pbs.twimg.com/media/CNPoEFuWIAA9fF4.jpg  |
|  73     | http://pbs.twimg.com/media/CNPh_lbWUAAMghO.jpg  |
|  65     | http://pbs.twimg.com/media/CNP81ucWoAAS66Y.jpg  |
|---------+-------------------------------------------------|
```
## Les 20 sentiments dominants
```
|-------+---------------------|
|  Nb   | Hashtag             |
|-------+---------------------|
|  9865 | viandesdefrance     |
|  1782 | govegan             |
|  1300 | eleveurs            |
|  1180 | vegan               |
|  864  | fnsea               |
|  837  | farm24              |
|  787  | farm365             |
|  675  | cop21               |
|  530  | mort                |
|  360  | think               |
|  284  | adp2015             |
|  264  | elevage             |
|  235  | cadavresdefrance    |
|  215  | choice              |
|  207  | animaux             |
|  202  | animalrights        |
|  157  | adp                 |
|  136  | confpaysanne        |
|  124  | plansoutienelevage  |
|  122  | viandesouffrance    |
|-------+---------------------|
```

## Les 15 comptes les plus retweetés
```
|------------+--------------+-----------------|
|  Nb_rtweet | Nb_Followers | Compte          |
|------------+--------------+-----------------|
|  1123      | 134          | MarieC_Vegan    |
|  670       | 2078         | VeganKings      |
|  506       | 671          | Veganitosaurux  |
|  446       | 658          | Fredbouba       |
|  322       | 299          | Maissane1993    |
|  309       | 657          | AlexAumkara     |
|  298       | 615          | wevegan         |
|  272       | 59130        | SLeFoll         |
|  249       | 321          | fallouchery66   |
|  237       | 30           | RadisQuiTweet   |
|  214       | 1935         | VCommeVegan     |
|  177       | 2990         | AnimaVeg        |
|  159       | 11243        | L214            |
|  145       | 1079         | boohvegan       |
|  126       | 3637         | policedutweet   |
|------------+--------------+-----------------|
```

## Les 15 comptes ayant le plus tweeté 
```
|-----------+--------------+------------------|
|  Nb_tweet | Nb_Followers | Compte           |
|-----------+--------------+------------------|
|  1031     | 1690         | Inachiveg        |
|  480      | 30           | RadisQuiTweet    |
|  330      | 134          | MarieC_Vegan     |
|  257      | 1935         | VCommeVegan      |
|  249      | 658          | Fredbouba        |
|  200      | 170          | _Hope_74         |
|  174      | 2750         | GoVeganFree269   |
|  167      | 2078         | VeganKings       |
|  156      | 77           | theresemiket     |
|  136      | 952          | TweetVeganTweet  |
|  124      | 615          | wevegan          |
|  106      | 321          | fallouchery66    |
|  89       | 1001         | inner_force      |
|  81       | 4555         | FarmVoice365     |
|  80       | 788          | Da_Jimp          |
|-----------+--------------+------------------|
```

## Les 15 comptes les plus mentionnés 
```
|------+------------------|
|  Nb  | Compte           |
|------+------------------|
|  916 | SLeFoll          |
|  907 | MarieC_vegan     |
|  693 | VeganKings       |
|  509 | Veganitosaurux   |
|  455 | Fredbouba        |
|  386 | Min_Agriculture  |
|  335 | Maissane1993     |
|  317 | AlexAumkara      |
|  301 | wevegan          |
|  259 | fallouchery66    |
|  237 | Interbev_fr      |
|  219 | MarieC_Vegan     |
|  215 | VCommeVegan      |
|  203 | fhollande        |
|  189 | Touitocitron     |
|------+------------------|
```

## Analyse du pic du 25/08 entre 10h00 et 12h00

### Les 10 comptes les plus retweetés
```
|------------+--------------+-----------------|
|  Nb_rtweet | Nb_Followers | Compte          |
|------------+--------------+-----------------|
|  345       | 134          | MarieC_Vegan    |
|  231       | 658          | Fredbouba       |
|  207       | 2078         | VeganKings      |
|  190       | 671          | Veganitosaurux  |
|  74        | 1935         | VCommeVegan     |
|  73        | 59130        | SLeFoll         |
|  49        | 1079         | boohvegan       |
|  44        | 243          | WilkyMaloley    |
|  41        | 657          | AlexAumkara     |
|  40        | 321          | fallouchery66   |
|------------+--------------+-----------------|
```

### Les 10 comptes ayant le plus tweeté
```
|-----------+--------------+----------------|
|  Nb_tweet | Nb_Followers | Compte         |
|-----------+--------------+----------------|
|  297      | 1690         | Inachiveg      |
|  163      | 134          | MarieC_Vegan   |
|  124      | 30           | RadisQuiTweet  |
|  71       | 1935         | VCommeVegan    |
|  57       | 2078         | VeganKings     |
|  47       | 352          | PeSSouZiX      |
|  38       | 2739         | UnPortugais    |
|  37       | 170          | _Hope_74       |
|  33       | 658          | Fredbouba      |
|  31       | 76           | cloyann        |
|-----------+--------------+----------------|
```

## Distribution des tweets par canal

### iPhone
[![Courbe des tweets / iPhone](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/vdf_iphone.png)](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/vdf_iphone.png)

### Android
[![Courbe des tweets / Android](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/vdf_android.png)](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/vdf_android.png)

### Web
[![Courbe des tweets / Web](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/vdf_web.png)](https://raw.githubusercontent.com/ksahnine/datascience-twitter/master/img/vdf_web.png)
