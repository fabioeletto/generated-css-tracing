<template>
  <article class="profile-card">
    <div class="profile-card__header">
      <div>
        <p class="profile-card__eyebrow">Software Engineer</p>
        <h1 class="profile-card__title">Fabio Eletto</h1>
        <p class="profile-card__subtitle">
          Computer Science student focused on backend engineering, developer
          tooling, and modular software systems.
        </p>
      </div>

      <span class="profile-card__badge">Open to internships</span>
    </div>

    <div class="profile-card__meta">
      <div class="meta-item">
        <span class="meta-item__label">Location</span>
        <span class="meta-item__value">Karlsruhe, Germany</span>
      </div>

      <div class="meta-item">
        <span class="meta-item__label">Degree</span>
        <span class="meta-item__value">B.Sc. Computer Science</span>
      </div>

      <div class="meta-item">
        <span class="meta-item__label">Focus</span>
        <span class="meta-item__value">Kotlin, TypeScript, Backend</span>
      </div>
    </div>

    <div class="profile-card__footer">
      <a class="profile-card__button" href="mailto:fabio.eletto@web.de">
        Contact
      </a>
    </div>
  </article>
</template>

<style scoped lang="scss">
.profile-card {
  --button-bg: var(--accent);
  --button-text: #ffffff;

  width: min(100%, 720px);
  padding: $space-5;
  border: 1px solid var(--card-border);
  border-radius: $radius-lg;
  background: linear-gradient(
    180deg,
    rgba(255, 255, 255, 0.98) 0%,
    rgba(248, 250, 252, 0.96) 100%
  );
  box-shadow: $shadow;
  backdrop-filter: blur(10px);

  &__header {
    display: flex;
    justify-content: space-between;
    gap: $space-4;
    margin-bottom: $space-4;
  }

  &__eyebrow {
    margin: 0 0 $space-1;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--accent);
  }

  &__title {
    margin: 0;
    font-size: clamp(2rem, 4vw, 2.75rem);
    line-height: 1.05;
  }

  &__subtitle {
    margin: $space-2 0 0;
    max-width: 56ch;
    font-size: 1rem;
    line-height: 1.65;
    color: var(--text-muted);
  }

  &__badge {
    align-self: flex-start;
    padding: 0.55rem 0.85rem;
    border: 1px solid rgba(37, 99, 235, 0.18);
    border-radius: 999px;
    background: rgba(37, 99, 235, 0.08);
    color: var(--accent);
    font-size: 0.9rem;
    font-weight: 600;
    white-space: nowrap;
  }

  &__meta {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: $space-3;
    margin-bottom: $space-4;
  }

  &__button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0.85rem 1.15rem;
    border-radius: $radius-md;
    background: var(--button-bg);
    color: var(--button-text);
    font-weight: 600;
    text-decoration: none;
    box-shadow:
      0 10px 30px rgba(37, 99, 235, 0.22),
      inset 0 1px 0 rgba(255, 255, 255, 0.18);
    transition:
      transform 160ms ease,
      box-shadow 160ms ease,
      background-color 160ms ease;

    &:hover {
      --button-bg: var(--accent-hover);
      transform: translateY(-1px);
      box-shadow:
        0 14px 34px rgba(37, 99, 235, 0.28),
        inset 0 1px 0 rgba(255, 255, 255, 0.18);
    }

    &:focus-visible {
      outline: 3px solid rgba(37, 99, 235, 0.22);
      outline-offset: 3px;
    }
  }
}

.meta-item {
  padding: $space-3;
  border: 1px solid $border;
  border-radius: $radius-md;
  background: rgba(255, 255, 255, 0.7);

  &__label {
    display: block;
    margin-bottom: 0.35rem;
    font-size: 0.8rem;
    font-weight: 600;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  &__value {
    font-size: 0.98rem;
    font-weight: 600;
    color: var(--text-main);
  }
}

@include respond-sm {
  .profile-card {
    padding: $space-4;

    &__header {
      flex-direction: column;
    }

    &__meta {
      grid-template-columns: 1fr;
    }

    &__badge {
      white-space: normal;
    }
  }
}
</style>
