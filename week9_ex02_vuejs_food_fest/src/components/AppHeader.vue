<template>
  <header class="header">
    <div class="header__inner">
      <p class="header__eyebrow">Cape Town · 12–13 September 2025</p>
      <h1 class="header__title">
        Food<span class="header__title--accent">Fest</span>
      </h1>
      <p class="header__sub">
        Two days. Sixty vendors. One unforgettable weekend.<br />
        Choose your seat at the table.
      </p>
    </div>
    <div class="header__wave" aria-hidden="true">
      <svg
        viewBox="0 0 1440 80"
        xmlns="http://www.w3.org/2000/svg"
        preserveAspectRatio="none"
      >
        <path
          d="M0,40 C360,80 1080,0 1440,40 L1440,80 L0,80 Z"
          fill="var(--col-bg)"
        />
      </svg>
    </div>
  </header>
</template>

<script>
export default { name: "AppHeader" };
</script>

<style scoped>
.header {
  background: var(--col-text);
  color: var(--col-featured-text);
  text-align: center;
  padding: 5rem 1.5rem 2rem;
  position: relative;
  overflow: hidden;
}

.header::before {
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(
    ellipse at 60% 0%,
    rgba(212, 149, 26, 0.25) 0%,
    transparent 70%
  );
  pointer-events: none;
}

.header__inner {
  position: relative;
  z-index: 1;
}

.header__eyebrow {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--col-featured-accent);
  margin-bottom: 1rem;
}

.header__title {
  font-family: "Playfair Display", serif;
  font-size: clamp(4rem, 12vw, 9rem);
  font-weight: 900;
  line-height: 0.9;
  letter-spacing: -0.02em;
  margin-bottom: 1.5rem;
}

.header__title--accent {
  color: var(--col-featured-accent);
}

.header__sub {
  font-size: clamp(1rem, 2vw, 1.2rem);
  color: rgba(253, 248, 242, 0.75);
  line-height: 1.7;
  max-width: 480px;
  margin: 0 auto;
}

.header__wave {
  margin-top: 3rem;
  height: 80px;
  line-height: 0;
}
.header__wave svg {
  width: 100%;
  height: 100%;
  display: block;
}
</style>
