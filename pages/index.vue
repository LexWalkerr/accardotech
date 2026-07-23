<template>
    <div>
        <landing-view />
        <!-- <slide-show /> -->
        <about />
        <what-we-do />
        <sec1 />
        <sec2 />
        <sec3 />
        <sec4 />
        <sec5 />
        <testimonials />
        <emily />
        <jake />
        <samantha />
        <liam />
        <!-- <sophia /> -->
        <talk-to-us />
        <!-- <career /> -->
        <footer-view />
    </div>
</template>

<script>
import AOS from 'aos';
import 'aos/dist/aos.css';
import career from '~/components/career.vue';

export default {
  components: { career },
  mounted() {
    AOS.init(
      {
      offset: 200,
      duration: 800,
      easing: 'ease-in-out',
      // delay: 100,
    }
    );
  },
};
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Sofia+Sans:ital,wght@0,1..1000;1,1..1000&family=Sora:wght@100..800&display=swap');
  body, p, h2, i, button, ul, li, a {
    /* font-family: 'Montserrat', sans-serif; */
    font-family: "Sofia Sans", sans-serif;
  }
</style>
