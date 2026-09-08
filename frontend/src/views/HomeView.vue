<script setup lang="ts"></script>

<template>
  <section>
    <aside id="introContainer">
      <h1>THE WEB<br />RE-DE-IMAGINED</h1>
      <svg
        xmlns="http://www.w3.org/2000/svg"
        xmlns:xlink="http://www.w3.org/1999/xlink"
        version="1.1"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        id="homeDecagonDecoration"
      >
        <path
          d="M23,12L20.56,9.22L20.9,5.54L17.29,4.72L15.4,1.54L12,3L8.6,1.54L6.71,4.72L3.1,5.53L3.44,9.21L1,12L3.44,14.78L3.1,18.47L6.71,19.29L8.6,22.47L12,21L15.4,22.46L17.29,19.28L20.9,18.46L20.56,14.78L23,12Z"
          stroke-linejoin="bevel"
        />
      </svg>
      <svg
        xmlns="http://www.w3.org/2000/svg"
        xmlns:xlink="http://www.w3.org/1999/xlink"
        version="1.1"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        id="homeDecagonShadow"
      >
        <path
          d="M23,12L20.56,9.22L20.9,5.54L17.29,4.72L15.4,1.54L12,3L8.6,1.54L6.71,4.72L3.1,5.53L3.44,9.21L1,12L3.44,14.78L3.1,18.47L6.71,19.29L8.6,22.47L12,21L15.4,22.46L17.29,19.28L20.9,18.46L20.56,14.78L23,12Z"
          stroke-linejoin="bevel"
        />
      </svg>
    </aside>
    <p>Introducing Victoria Andreasen™</p>
  </section>
  <hr />
  <h2>Introducing new Full-Stack Developement</h2>
  <ul>
    <!-- placeholder for skills list -->
    <li>html</li>
    <li>css</li>
    <li>javascript</li>
    <li>typescript</li>
    <li>vue</li>
    <li>node</li>
    <li>express</li>
    <li>Django</li>
    <li>mongodb</li>
    <li>sql</li>
    <li>NoSQL</li>
    <li>git</li>
    <li>github</li>
  </ul>
  <div class="scanlines">
    <div class="jpg"></div>
  </div>
</template>

<style scoped>
section {
  height: fit-content;
  background-color: #2112aa;
  min-height: 100vh;
  padding: 10vh 10vw 5vh 10vw;
}
h1 {
  position: relative;
  margin: auto 0;
  font-size: 3rem;
  font-family: "Share Tech Mono", "JetBrains Mono", "Roboto", sans-serif;
  -webkit-text-stroke: 1px black;
  align-self: center;
  z-index: 3;
  text-shadow:
    3px 3px 0 #000,
    -1px -1px 0 #000,
    1px -1px 0 #000,
    -1px 1px 0 #000,
    1px 1px 0 #000;
  transform: rotate(-7deg);
  filter: drop-shadow(0 0 2px #fffaf04c);
}
#introContainer {
  padding-top: 5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: fit-content;
  justify-content: center;
  position: relative;
}
#homeDecagonDecoration {
  fill: #a0a03b;
  filter: drop-shadow(0px 0px 5px #f0e68c65);
  position: absolute;
  bottom: 0;
  left: 50%;
  right: 50%;
  transform: translate(-50%, 30%);
  animation: spin 30s linear infinite;
  height: 20rem;
  width: 20rem;
  z-index: 1;
}
#homeDecagonShadow {
  fill: #0d0d0d;
  filter: drop-shadow(0px 0px 5px #89898865);
  position: absolute;
  bottom: 0;
  left: 50%;
  right: 50%;
  z-index: 0;
  transform: translate(-50%, 33%);
  animation: spinOffset 30s linear infinite;
  height: 20rem;
  width: 20rem;
}

@keyframes spin {
  0% {
    transform: translate(-50%, 30%) rotate(0deg) scale(0.8);
  }
  50% {
    transform: translate(-50%, 30%) rotate(180deg) scale(1);
  }
  100% {
    transform: translate(-50%, 30%) rotate(360deg) scale(0.8);
  }
}
@keyframes spinOffset {
  0% {
    transform: translate(-50%, 33%) rotate(0deg) scale(0.8);
  }
  50% {
    transform: translate(-50%, 33%) rotate(180deg) scale(1);
  }
  100% {
    transform: translate(-50%, 33%) rotate(360deg) scale(0.8);
  }
}
.scanlines {
  overflow: hidden;
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  opacity: 0.3;
  z-index: 2;
}
.scanlines:before,
.scanlines:after {
  display: block;
  pointer-events: none;
  content: "";
  position: absolute;
}
.scanlines:before {
  width: 100%;
  height: 2px;
  z-index: 2147483649;
  background: rgba(0, 0, 0, 0.3);
  opacity: 0.75;
  animation: scanline 6s linear infinite;
}
.scanlines:after {
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 2147483648;
  background: linear-gradient(
    to bottom,
    transparent 50%,
    rgba(0, 0, 0, 0.3) 51%
  );
  background-size: 100% 4px;
  animation: scanlines 1s steps(60) infinite;
}

/* ANIMATE UNIQUE SCANLINE */
@keyframes scanline {
  0% {
    transform: translate3d(0, 200000%, 0);
  }
}
@keyframes scanlines {
  0% {
    background-position: 0 50%;
  }
}
div {
  margin: 0;
  padding: 0;
}
div.scanlines {
  position: absolute;
}
div .jpg {
  width: 100vw;
  height: 100vh;
  border: none;
}
.jpg {
  background: url("https://upload.wikimedia.org/wikipedia/commons/thumb/a/aa/Philips_PM5544.svg/800px-Philips_PM5544.svg.png")
    no-repeat;
  background-size: cover;
}
body {
  position: relative;
  background: #1b1b1b;
}
</style>
