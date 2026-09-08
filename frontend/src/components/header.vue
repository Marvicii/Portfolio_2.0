<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const isMobile = ref(false);
const isMobileMenuOpen = ref(false);

const checkIsMobile = () => {
  isMobile.value = window.innerWidth <= 640;
};
onMounted(() => {
  checkIsMobile();
  window.addEventListener("resize", checkIsMobile);
});
onUnmounted(() => {
  window.removeEventListener("resize", checkIsMobile);
});
const openOrCloseMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value;
};
</script>

<template>
  <head>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&family=Roboto:ital,wght@0,100..900;1,100..900&family=Share+Tech+Mono&display=swap"
      rel="stylesheet"
    />
  </head>
  <header>
    <nav :class="{ 'mobile-menu-open': isMobileMenuOpen }">
      <router-link to="/"
        ><svg
          width="570"
          height="570"
          viewBox="0 0 570 570"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
          id="headerLogo"
        >
          <circle cx="285" cy="285" r="280" stroke-width="10" />
          <circle cx="133" cy="285" r="40" stroke-width="10" />
          <circle cx="437" cy="285" r="40" stroke-width="10" />
          <path
            d="M396.42 425.6C398.286 427.175 400.074 428.756 401.785 430.336C402.532 431.025 403.265 431.715 403.983 432.404C376.597 453.612 336.286 472.47 279.468 472.968C222.689 473.467 182.432 454.776 155.091 433.418C155.854 432.695 156.633 431.971 157.429 431.248C159.11 429.718 160.866 428.185 162.695 426.657C188.428 446.318 226.128 463.436 279.38 462.968C332.77 462.5 370.601 445.17 396.42 425.6Z"
          />
          <path
            d="M108.615 366.878C111.158 365.8 114.092 366.989 115.17 369.531C115.172 369.537 115.177 369.547 115.183 369.56C115.197 369.594 115.222 369.65 115.257 369.728C115.327 369.885 115.437 370.132 115.591 370.46C115.898 371.117 116.376 372.104 117.033 373.375C118.349 375.917 120.385 379.589 123.227 384.011C127.26 390.286 132.905 398.053 140.4 406.245C139.324 407.182 138.269 408.121 137.236 409.06C135.79 410.376 134.388 411.693 133.029 413.006C125.092 404.331 119.107 396.096 114.814 389.418C111.787 384.707 109.596 380.761 108.151 377.97C107.429 376.575 106.893 375.466 106.532 374.694C106.352 374.308 106.215 374.006 106.12 373.794C106.073 373.688 106.036 373.603 106.01 373.543C105.997 373.513 105.986 373.488 105.978 373.469C105.975 373.46 105.971 373.452 105.969 373.446C105.968 373.443 105.966 373.44 105.965 373.438C105.963 373.435 105.962 373.432 110.326 371.583L105.962 373.432C104.884 370.89 106.073 367.955 108.615 366.878Z"
          />
          <path
            d="M444 369.473C445.107 366.947 448.053 365.795 450.581 366.899C453.111 368.005 454.266 370.952 453.161 373.482L449.051 371.687C453.16 373.483 453.16 373.486 453.158 373.489C453.157 373.491 453.156 373.494 453.154 373.497C453.152 373.503 453.149 373.511 453.145 373.52C453.136 373.538 453.126 373.563 453.112 373.592C453.086 373.652 453.048 373.734 453.001 373.838C452.906 374.046 452.768 374.342 452.586 374.72C452.222 375.477 451.681 376.562 450.954 377.929C449.5 380.663 447.296 384.528 444.254 389.149C439.975 395.648 434.026 403.655 426.163 412.124C424.861 410.849 423.519 409.571 422.136 408.295C421.06 407.301 419.959 406.31 418.835 405.32C426.27 397.314 431.882 389.755 435.901 383.65C438.756 379.314 440.804 375.719 442.126 373.233C442.787 371.991 443.266 371.026 443.574 370.384C443.728 370.064 443.84 369.824 443.91 369.672C443.945 369.595 443.97 369.541 443.984 369.508C443.991 369.492 443.996 369.481 443.998 369.476C443.999 369.474 444 369.473 444 369.473Z"
          />
          <path
            d="M444 369.473C445.107 366.947 448.053 365.795 450.581 366.899C453.111 368.005 454.266 370.952 453.161 373.482L449.051 371.687C453.16 373.483 453.16 373.486 453.158 373.489C453.157 373.491 453.156 373.494 453.154 373.497C453.152 373.503 453.149 373.511 453.145 373.52C453.136 373.538 453.126 373.563 453.112 373.592C453.086 373.652 453.048 373.734 453.001 373.838C452.906 374.046 452.768 374.342 452.586 374.72C452.222 375.477 451.681 376.562 450.954 377.929C449.5 380.663 447.296 384.528 444.254 389.149C438.171 398.388 428.718 410.681 415.178 423.004C388.808 447.002 347.062 470.984 285 472.859V462.854C344.233 460.99 383.664 438.16 408.446 415.607C421.258 403.947 430.188 392.328 435.901 383.65C438.756 379.314 440.804 375.719 442.126 373.233C442.787 371.991 443.266 371.026 443.574 370.384C443.728 370.064 443.84 369.824 443.91 369.672C443.945 369.595 443.97 369.541 443.984 369.508C443.991 369.492 443.996 369.481 443.998 369.476C443.999 369.474 444 369.473 444 369.473Z"
          />
          <path
            d="M132.979 427.333C134.282 428.608 135.625 429.887 137.009 431.164C138.084 432.157 139.185 433.148 140.309 434.138C132.874 442.144 127.262 449.704 123.243 455.809C120.388 460.145 118.341 463.739 117.018 466.226C116.357 467.468 115.879 468.433 115.57 469.074C115.416 469.395 115.304 469.634 115.234 469.787C115.199 469.863 115.174 469.918 115.16 469.95C115.153 469.966 115.148 469.978 115.146 469.982C115.145 469.984 115.144 469.985 115.144 469.985C114.037 472.512 111.092 473.664 108.563 472.56C106.033 471.454 104.878 468.507 105.983 465.977L110.094 467.772C105.984 465.976 105.985 465.973 105.986 465.97C105.987 465.968 105.989 465.965 105.99 465.962C105.993 465.956 105.996 465.948 106 465.939C106.008 465.92 106.019 465.896 106.032 465.866C106.059 465.807 106.096 465.725 106.143 465.621C106.239 465.413 106.376 465.116 106.558 464.738C106.922 463.982 107.463 462.896 108.19 461.529C109.644 458.796 111.848 454.931 114.89 450.31C119.169 443.811 125.116 435.801 132.979 427.333Z"
          />
          <path
            d="M426.114 426.452C434.051 435.127 440.037 443.362 444.33 450.041C447.357 454.752 449.549 458.697 450.993 461.488C451.715 462.884 452.251 463.992 452.612 464.765C452.792 465.151 452.93 465.453 453.024 465.665C453.071 465.771 453.108 465.856 453.135 465.916C453.148 465.946 453.158 465.971 453.166 465.989C453.17 465.998 453.173 466.006 453.176 466.013C453.177 466.016 453.179 466.019 453.179 466.021C453.181 466.024 453.182 466.027 448.818 467.876L453.182 466.026C454.26 468.569 453.072 471.504 450.529 472.581C447.987 473.658 445.052 472.47 443.974 469.928C443.972 469.922 443.968 469.912 443.962 469.898C443.947 469.865 443.922 469.809 443.887 469.73C443.818 469.574 443.707 469.327 443.553 468.999C443.246 468.342 442.769 467.355 442.111 466.084C440.795 463.542 438.76 459.869 435.918 455.447C431.885 449.172 426.239 441.404 418.744 433.212C419.82 432.275 420.876 431.338 421.908 430.398C423.354 429.082 424.755 427.765 426.114 426.452Z"
          />
          <path
            d="M279.677 366.49C336.455 365.992 376.712 384.681 404.053 406.04C403.29 406.763 402.511 407.487 401.716 408.211C400.034 409.741 398.278 411.272 396.448 412.801C370.715 393.14 333.015 376.023 279.764 376.49C226.374 376.959 188.543 394.288 162.724 413.857C160.859 412.283 159.07 410.703 157.359 409.123C156.612 408.433 155.879 407.743 155.16 407.054C182.546 385.845 222.858 366.989 279.677 366.49Z"
          />
          <path
            d="M279.677 366.49C281.467 366.475 283.242 366.478 285 366.5V376.502C283.272 376.48 281.526 376.475 279.764 376.49C217.394 377.038 176.256 400.592 150.698 423.852C137.886 435.511 128.956 447.131 123.243 455.809C120.388 460.145 118.341 463.739 117.018 466.226C116.357 467.468 115.879 468.433 115.57 469.074C115.416 469.395 115.304 469.634 115.234 469.787C115.199 469.863 115.174 469.918 115.16 469.95C115.153 469.966 115.148 469.978 115.146 469.982C115.145 469.984 115.144 469.985 115.144 469.985C114.037 472.512 111.092 473.664 108.563 472.56C106.033 471.454 104.878 468.507 105.983 465.977L110.094 467.772C105.999 465.983 105.985 465.973 105.986 465.97C105.987 465.968 105.989 465.965 105.99 465.962C105.993 465.956 105.996 465.948 106 465.939C106.008 465.92 106.019 465.896 106.032 465.866C106.059 465.807 106.096 465.725 106.143 465.621C106.239 465.413 106.376 465.116 106.558 464.738C106.922 463.982 107.463 462.896 108.19 461.529C109.644 458.796 111.848 454.931 114.89 450.31C120.973 441.071 130.427 428.777 143.967 416.455C171.113 391.75 214.552 367.062 279.677 366.49Z"
          />
        </svg>
      </router-link>
      <ul class="nav-links">
        <router-link class="nav-link" to="/projects"
          >What i made<br />
          <hr
        /></router-link>
        <router-link class="nav-link" to="/about"
          >Who i am<br />
          <hr
        /></router-link>
        <router-link class="nav-link" to="/contact"
          >How to get me<br />
          <hr
        /></router-link>
      </ul>
      <svg
        v-if="isMobile"
        v-on:click="openOrCloseMenu"
        id="mobileMenuButton"
        width="92"
        height="63"
        viewBox="0 0 92 63"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <path
          d="M9.82898 4.99999L81.9696 5L45.8993 54.5098L9.82898 4.99999Z"
          stroke-width="10"
        />
      </svg>
    </nav>
  </header>
</template>

<style scoped>
nav {
  z-index: 1000;
  position: fixed;
  top: 0;
  left: 0;
  display: flex;
  flex-direction: row;
  width: 100%;
  height: fit-content;
  padding: 1vh 5vw;
  box-sizing: border-box;
  gap: 2rem;
  align-items: center;
  justify-content: space-between;
  background: linear-gradient(
    180deg,
    rgba(0, 0, 15, 0.5) 50%,
    rgba(83, 83, 237, 0) 100%
  );
}

nav > :first-child {
  margin-right: auto;
}

.nav-links {
  display: flex;
  padding: 0;
  margin: 0;
  align-items: center;
  gap: 2rem;
  margin-left: auto;
}

nav * {
  font-family: "Share Tech Mono", "JetBrains Mono", "Roboto", sans-serif;
}
#headerLogo {
  transition: all 0.2s ease-in-out;
  height: auto;
  width: auto;
  max-height: 3.5rem;
  display: block;
  filter: drop-shadow(0px 0px 2px #fffaf0);
}
#headerLogo:hover {
  transform: scale(1.1) rotate(5deg);
  filter: drop-shadow(0px 0px 5px #fffaf0);
}
#headerLogo > circle {
  stroke: #fffaf0;
  transition: all 0.2s ease-in-out;
}
#headerLogo > path {
  fill: #fffaf0;
  transition: all 0.2s ease-in-out;
}
#headerLogo:hover > circle {
  stroke: #f0e68c;
}
#headerLogo:hover > path {
  fill: #f0e68c;
}
.nav-link {
  transition: all 0.2s ease-in-out;
  text-decoration: none;
  color: #fffaf0;
  font-size: 1.2rem;
  text-shadow: 0px 0px 3px #fffaf0;
  position: relative;
  height: fit-content;
}
.nav-link > hr {
  position: absolute;
  bottom: -0.2rem;
  margin: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0.1rem;
  border-radius: 100px;
  background-color: #fffaf0;
  border: none;
  box-shadow: 0px 0px 3px #fffaf0;
  opacity: 0;
  transition: all 0.2s ease-in-out;
}
.nav-link:hover {
  color: #f0e68c;
  transform: scale(1.05);
  text-shadow: 0px 0px 5px #f0e68c;
}
.nav-link:hover > hr {
  width: 100%;
  opacity: 1;
  background-color: #f0e68c;
  box-shadow: 0px 0px 5px #f0e68c;
}
@media screen and (max-width: 640px) {
  nav {
    top: 0;
    transform: translateY(-100%);
    transition: transform 0.3s ease-in-out;
    gap: 2rem;
    padding: 2rem 2rem 3rem 2rem;
    justify-content: space-evenly;
    text-align: right;
    background: linear-gradient(
      180deg,
      rgba(0, 0, 15, 0.5) 90%,
      rgba(83, 83, 237, 0) 100%
    );
  }
  .mobile-menu-open {
    transform: translateY(0);
  }
  .mobile-menu-open > #mobileMenuButton {
    rotate: 180deg;
  }

  nav > :first-child {
    margin-right: 0;
  }

  .nav-links {
    flex-direction: column;
    align-items: end;
    margin-left: 0;
    gap: 2rem;
  }
  #headerLogo {
    height: 5rem;
    width: 5rem;
    max-height: 5rem;
  }
}
@media screen and (max-width: 1007px) and (min-width: 641px) {
  nav {
    justify-content: space-between;
  }

  .nav-links {
    gap: 2rem;
  }

  .nav-link {
    font-size: 1.15rem;
  }
}
#mobileMenuButton {
  transition: all 0.3s ease-in-out;
  fill: none;
  stroke: #fffaf0;
  width: fit-content;
  height: 2rem;
  padding: 1rem;
  position: absolute;
  bottom: -4rem;
  cursor: pointer;
  background: radial-gradient(
    circle,
    rgba(0, 0, 15, 0.7) 0%,
    rgba(0, 0, 0, 0.01) 60%
  );
}
#mobileMenuButton:hover {
  stroke: #f0e68c;
  transform: scale(1.1);
}
</style>
