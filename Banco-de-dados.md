O banco de dados que utilizaremos será oriundo da API do Spotify.
Esses dados serão dinâmicos, já que esses dados vão variar conforme a entrada do usuário.

#### Exemplo:
O usuário deseja buscar a rede de artistas relacionados ao artista "**Charlie Puth**", e a API responde em formato JSON a rede de artistas relacionados a ele:
```json
{
    "artists": [
        {
            "external_urls": {
                "spotify": "https://open.spotify.com/artist/6T5tfhQCknKG4UnH90qGnz"
            },
            "followers": {
                "href": null,
                "total": 4320845
            },
            "genres": [
                "dance pop",
                "edm",
                "pop",
                "post-teen pop"
            ],
            "href": "https://api.spotify.com/v1/artists/6T5tfhQCknKG4UnH90qGnz",
            "id": "6T5tfhQCknKG4UnH90qGnz",
            "images": [
                {
                    "height": 640,
                    "url": "https://i.scdn.co/image/ab6761610000e5ebf516ed43c65fe21e21a7c5bd",
                    "width": 640
                },
                {
                    "height": 320,
                    "url": "https://i.scdn.co/image/ab67616100005174f516ed43c65fe21e21a7c5bd",
                    "width": 320
                },
                {
                    "height": 160,
                    "url": "https://i.scdn.co/image/ab6761610000f178f516ed43c65fe21e21a7c5bd",
                    "width": 160
                }
            ],
            "name": "DNCE",
            "popularity": 69,
            "type": "artist",
            "uri": "spotify:artist:6T5tfhQCknKG4UnH90qGnz"
        },
        {
            "external_urls": {
                "spotify": "https://open.spotify.com/artist/4Rxn7Im3LGfyRkY2FlHhWi"
            },
            "followers": {
                "href": null,
                "total": 8488293
            },
            "genres": [
                "dance pop",
                "edm",
                "pop",
                "post-teen pop"
            ],
            "href": "https://api.spotify.com/v1/artists/4Rxn7Im3LGfyRkY2FlHhWi",
            "id": "4Rxn7Im3LGfyRkY2FlHhWi",
            "images": [
                {
                    "height": 640,
                    "url": "https://i.scdn.co/image/ab6761610000e5eb225866e7b8ec2b75733d5a27",
                    "width": 640
                },
                {
                    "height": 320,
                    "url": "https://i.scdn.co/image/ab67616100005174225866e7b8ec2b75733d5a27",
                    "width": 320
                },
                {
                    "height": 160,
                    "url": "https://i.scdn.co/image/ab6761610000f178225866e7b8ec2b75733d5a27",
                    "width": 160
                }
            ],
            "name": "Nick Jonas",
            "popularity": 63,
            "type": "artist",
            "uri": "spotify:artist:4Rxn7Im3LGfyRkY2FlHhWi"
        },
        {
            "external_urls": {
                "spotify": "https://open.spotify.com/artist/1bqxdqvUtPWZri43cKHac8"
            },
            "followers": {
                "href": null,
                "total": 778612
            },
            "genres": [
                "dance pop",
                "pop",
                "post-teen pop",
                "viral pop"
            ],
            "href": "https://api.spotify.com/v1/artists/1bqxdqvUtPWZri43cKHac8",
            "id": "1bqxdqvUtPWZri43cKHac8",
            "images": [
                {
                    "height": 640,
                    "url": "https://i.scdn.co/image/ab6761610000e5eb354a84cfb27458618bca3ecb",
                    "width": 640
                },
                {
                    "height": 320,
                    "url": "https://i.scdn.co/image/ab67616100005174354a84cfb27458618bca3ecb",
                    "width": 320
                },
                {
                    "height": 160,
                    "url": "https://i.scdn.co/image/ab6761610000f178354a84cfb27458618bca3ecb",
                    "width": 160
                }
            ],
            "name": "MAX",
            "popularity": 69,
            "type": "artist",
            "uri": "spotify:artist:1bqxdqvUtPWZri43cKHac8"
        },
        {
            "external_urls": {
                "spotify": "https://open.spotify.com/artist/3WGpXCj9YhhfX11TToZcXP"
            },
            "followers": {
                "href": null,
                "total": 7288663
            },
            "genres": [
                "australian pop",
                "dance pop",
                "pop",
                "viral pop"
            ],
            "href": "https://api.spotify.com/v1/artists/3WGpXCj9YhhfX11TToZcXP",
            "id": "3WGpXCj9YhhfX11TToZcXP",
            "images": [
                {
                    "height": 640,
                    "url": "https://i.scdn.co/image/ab6761610000e5eb002eedc44fefe085daae10e4",
                    "width": 640
                },
                {
                    "height": 320,
                    "url": "https://i.scdn.co/image/ab67616100005174002eedc44fefe085daae10e4",
                    "width": 320
                },
                {
                    "height": 160,
                    "url": "https://i.scdn.co/image/ab6761610000f178002eedc44fefe085daae10e4",
                    "width": 160
                }
            ],
            "name": "Troye Sivan",
            "popularity": 75,
            "type": "artist",
            "uri": "spotify:artist:3WGpXCj9YhhfX11TToZcXP"
        }
    ]
}
```