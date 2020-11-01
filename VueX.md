Source of data - 2 or more components try to change or manipulate the same piece of data

- __State__ == data
- __Getters__ = fonctions pour retourner des state == computed properties
- __Mutations__ = fonction pour changes des states == events
- __Actions__ :
  - Peut fetch des data d'un serveur et les envoyer vers le store
  - Peut valider un panier en traitant les data avec le serveur et renvoyer un succès ou un échec au store (? pas bien compris...)
  - Communiquer avec un backend d'api
  - Appels asynchrones à d'autres services

App -> Dispatch -> Action -> Commit -> Mutations -> Mutate -> State -> Update DOM -> App

Rangement des fichiers classiques:

/store

- Index.Js
- Action.js
- Mutations.js
- Modules
  - Cart.js
  - Products.js

Accessible dans nos templates via le liste $ devant la variable assignée à store, qui pas convention est $store.

__mapGetters__: doit être importer dans le fichier js root de l'app - Permet d'accéder  simplement aux getters de vuex via leur nom. Utile dans les computed via le spread opérateur: ...mapGetters(['leNomDuGetter']) au lieu de leNomDeMonComputed: function() { return this.$store.getters.leNomDuGetter}

__commit__: pour passer un évènement à notre store et particulièrement à __mutations__ qui gère les évènements, nous utilisons ce mot clé, dans le composants de la manière suivante: this.$store.commit('leNomDeLaMutation', 'leNomDeLEvenement')

__dispatch__: même chose que commit mais pour les __actions__ et sans argument.



