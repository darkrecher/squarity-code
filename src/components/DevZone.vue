<template>
  <div ref="devZone" class="dev-zone">
    <div class="dev-field-url">
      Url de l'image :&nbsp;
      <input ref="urlTileset" type="text">
      <button @click="sendGameSpec">
        Exécuter &#x25B6;
      </button>
    </div>
    <div class="dev-field-label">
      Config du jeu (en JSON) :
    </div>
    <div class="dev-field-json">
      <textarea ref="jsonConf" spellcheck="false" />
    </div>
    <div class="dev-field-label">
      Le code du jeu (en python) :
    </div>
    <div class="dev-field-python">
      <textarea ref="gameCode" spellcheck="false" />
    </div>
  </div>
</template>

<script>

import gameLoader from '../classes/GameLoader';

export default {
  name: 'DevZone',
  periodicLoadIndex: 0,

  props: {},

  mounted() {
    this.$refs.devZone.addEventListener('keydown', this.onKeyDown);
    if (gameLoader.mustLoadPeriodically()) {
      console.log('Start the periodic game reload.');
      setInterval(this.autoReloadCurrentDev, 2000);
    }
  },

  unmounted() {
    const elemDevZone = this.$refs.devZone;
    if (elemDevZone) {
      elemDevZone.removeEventListener('keydown', this.onKeyDown);
    }
  },

  methods: {

    sendGameSpec() {
      // https://openclassrooms.com/en/courses/5664336-create-a-web-application-with-vue-js/
      // 6535686-emit-events-to-parent-components
      // On peut passer des paramètres, en les indiquant après le nom du message émis.
      // Mais là, j'ai pas besoin de ça.
      this.$emit('updateGameSpec');
    },

    async fetchGameSpecFromLocHash() {

      const [idGame, urlGame] = gameLoader.idAndUrlFromLocHash();
      if (urlGame === null) {
        console.log('Le hash de l\'url ne correspond pas à un lien vers une définition de jeu.');
        return null;
      } else {
        const gameDetails = await gameLoader.fetchGameDetails(urlGame);
        if (gameDetails === null) {
          console.log('Le texte récupéré ne correspond pas à une définition de jeu.');
          return null;
        } else {
          const gameSpec = new gameLoader.gameSpec(
            gameDetails.urlTileset,
            gameDetails.jsonConf,
            gameDetails.gameCode,
            idGame,
          )
          this.$refs.urlTileset.value = gameSpec.urlTileset;
          this.$refs.jsonConf.value = gameSpec.jsonConf;
          this.$refs.gameCode.value = gameSpec.gameCode;
          return gameSpec;
        }
      }

    },

    fetchGameSpecFromFields() {
      const gameSpec = new gameLoader.gameSpec(
        this.$refs.urlTileset.value,
        this.$refs.jsonConf.value,
        this.$refs.gameCode.value,
      );
      return gameSpec;
    },

    onKeyDown(e) {
      // L'événement sera déclenché plusieurs fois si on reste appuyé sur les touches Ctrl+Entrée.
      // C'est pourri. Mais osef.
      // (Quand même pas de ma faute si le javascript a une gestion d'appuis de touches de prolo).
      //
      // https://stackoverflow.com/questions/905222/enter-key-press-event-in-javascript
      if (e.ctrlKey && e.key === 'Enter') {
        this.sendGameSpec();
        e.preventDefault();
      }
    },

    async autoReloadCurrentDev() {
      const response = await fetch('/gamedata/tutorials/periodical_load_index.txt');
      const responseText = await response.text();
      if (this.periodicLoadIndex === responseText) {
        return
      }
      await this.fetchGameSpecFromLocHash();
      this.sendGameSpec();
      this.periodicLoadIndex = responseText;
    }

  },
};
</script>

<style scoped>
.dev-zone {
  display: flex;
  flex-flow: column;
  height: 100%;
  padding-left: 0.2em;
  padding-right: 2em;
}

.dev-field-url {
  display: flex;
  padding-top: 0.6em;
}

.dev-field-url input {
  background-color: #202020;
  color: #C0C0C0;
  font-family: monospace;
  border: 1px solid #808080;
  flex: 1 1 auto;
  margin-right: 0.6em;
}

.dev-field-label {
  text-align: left;
  margin-top: 0.6em;
}

.dev-field-python {
  flex: 3 1 auto;
}

.dev-field-json {
  flex: 1 1 auto;
}

textarea {
  width: 100%;
  height: 100%;
  background-color: #202020;
  color: #C0C0C0;
  font-family: monospace;
  border: 1px solid #808080;
}

button {
  background-color: #909090;
  color: black;
  padding: 3px 3px 0px 3px;
}

</style>
