<template>
  <div class="container container_under_nav">
    <div
      class="jumbotron"
      :class="{ jumbotron__logged_in: getters.user().uid }"
    >
      <h1 class="display-4">Godhet Stavanger &ndash; 2026</h1>
      <!--remember year duplicated in wish.event and reg.event-->
      <p class="lead">1. - 5. juni</p>
      <p class="lead">
        Les
        <router-link to="/info">infoskriv om godhetsuken</router-link>
      </p>
      <hr class="my-4" />

      <div v-if="!getters.user() || !getters.user().uid">
        <p class="lead">
          For å <strong><em>melde deg på</em></strong
          >, <br />eller for å komme med forslag til
          <strong><em>oppdrag</em></strong
          >:
        </p>
        <a href="/auth">
          <button type="button" class="btn btn-primary btn-lg">
            Klikk her
          </button>
        </a>
      </div>
      <div v-else>
        <p class="lead logged_in" style="margin-bottom: 1.5em;">
          🔷 Du er logget inn 👍 Se videre:
        </p>
        <router-link to="/regs">
          <button type="button" class="btn btn-primary btn-lg mr-2 mt-3">
            Deltager-påmelding</button
          ><br />
        </router-link>
        <span class="lead mb-3 mr-4"
          >&ndash; for deg selv, eller på vegne av noen andre</span
        ><br />
        <router-link to="/wishes">
          <button type="button" class="btn btn-primary btn-lg mt-4">
            Meld inn oppdrag</button
          ><br />
        </router-link>
        <span class="lead mb-3"
          >&ndash; som noen (eller dere selv) kan utføre</span
        ><br />

        <router-link to="/teamreg">
          <button
            type="button"
            class="btn btn-light btn-lg mr-2 mt-3"
            style="box-shadow: rgba(0, 0, 0, 0.16) 0px 1px 4px;"
          >
            Bli teamleder</button
          ><br />
        </router-link>
        <span class="lead mb-3">&ndash; for "godhetsagenter" i huskirkene</span>
      </div>
    </div>
    Kontakt oss: stavanger@godhet.no

    <div class="video_wrapper">
      <iframe
        width="200"
        height="112"
        src="https://www.youtube.com/embed/--K_rM6p4IM"
        frameborder="0"
        allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>
    </div>

    I samarbeid med <a href="http://godhet.no">godhet.no</a>

    <div style="margin-top: 1em; color: silver;">
      <em>Oppdatert 14. april 2026</em>
    </div>
  </div>
</template>

<script>
import { getters, setters } from "../store";
export default {
  beforeCreate() {
    setters.setActiveNav("hjem");
  },
  data() {
    return {
      more: false,
    };
  },
  methods: {},
  computed: {
    getters() {
      return getters;
    },
  },
};
</script>

<style>
.video_wrapper {
  display: block;
  margin: 1em 0;
}

.jumbotron__logged_in {
  background-color: #cfffdd;
}

.logged_in {
  background-color: white;
  padding: 4px 16px;
  position: relative;
  /* left: -16px; */
  border-left: solid blue 2px;
}
</style>
