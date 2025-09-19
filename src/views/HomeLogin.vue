<template>
  <div></div>
</template>

<script>
export default {
  name: 'HomeLogin',
  mounted() {
    this.detectDeviceAndRedirect();
  },
  methods: {
    detectDeviceAndRedirect() {
      const isMobile = this.isMobileDevice();

      if (isMobile) {
        this.$router.replace('/loginmobile');
      } else {
        this.$router.replace('/login');
      }
    },

    isMobileDevice() {
      const userAgent = navigator.userAgent || navigator.vendor || window.opera;
      const mobileRegex = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i;

      if (mobileRegex.test(userAgent)) {
        return true;
      }

      if (window.innerWidth <= 768) {
        return true;
      }

      if ('ontouchstart' in window || navigator.maxTouchPoints > 0) {
        return true;
      }

      return false;
    }
  }
}
</script>
