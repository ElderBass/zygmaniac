<script setup lang="ts">
import PageBackButton from "@/components/ui/PageBackButton.vue";
</script>

<template>
    <section class="contact-page page-shell">
        <PageBackButton class="contact-page__back" />

        <p class="eyebrow">say hello</p>
        <h1 class="page-title">contact</h1>

        <address class="contact-page__links">
            <a class="contact-card" href="mailto:jzygarlicke@gmail.com">
                <span>
                    <span class="contact-card__label">email</span>
                    <span class="contact-card__value">jzygarlicke@gmail.com</span>
                </span>
                <span class="contact-card__cue" aria-hidden="true">send</span>
            </a>
            <a
                class="contact-card"
                href="https://www.instagram.com/teh_question/"
                target="_blank"
                rel="noreferrer"
            >
                <span>
                    <span class="contact-card__label">personal instagram</span>
                    <span class="contact-card__value">@teh_question</span>
                </span>
                <span class="contact-card__cue" aria-hidden="true">open</span>
            </a>
            <a
                class="contact-card"
                href="https://www.instagram.com/crownheightswritersgroup"
                target="_blank"
                rel="noreferrer"
            >
                <span>
                    <span class="contact-card__label">writing group</span>
                    <span class="contact-card__value"
                        >@crownheightswritersgroup</span
                    >
                </span>
                <span class="contact-card__cue" aria-hidden="true">open</span>
            </a>
        </address>
    </section>
</template>

<style scoped>
.contact-page {
    min-height: calc(100vh - var(--header-height));
}

.contact-page__back {
    margin-bottom: 1.5rem;
}

.contact-page .page-title {
    letter-spacing: 0.04em;
}

.contact-page__links {
    display: grid;
    max-width: 34rem;
    gap: 0.85rem;
    margin-top: 2.6rem;
    font-style: normal;
}

.contact-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding: 1rem 1.1rem;
    border: 1px solid var(--color-border);
    border-radius: 1rem;
    background: rgba(244, 244, 239, 0.035);
    color: var(--color-text);
    text-decoration: none;
    transition:
        border-color 180ms ease,
        background-color 180ms ease,
        color 180ms ease,
        transform 180ms var(--ease-out);
}

.contact-card:hover,
.contact-card:focus-visible {
    border-color: var(--color-accent-muted);
    background: rgba(34, 166, 83, 0.08);
    color: var(--color-accent-bright);
    transform: translateY(-2px);
}

.contact-card:focus-visible {
    outline: 2px solid var(--color-accent);
    outline-offset: 4px;
}

.contact-card__label {
    display: block;
    margin-bottom: 0.35rem;
    color: var(--color-text-muted);
    font-family: var(--font-mono);
    font-size: 0.68rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
}

.contact-card__value {
    display: block;
    font-size: clamp(1rem, 2vw, 1.2rem);
    font-weight: 700;
    letter-spacing: -0.01em;
}

.contact-card__cue {
    flex: 0 0 auto;
    color: var(--color-accent);
    font-family: var(--font-mono);
    font-size: 0.68rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
}

@media (max-width: 520px) {
    .contact-card {
        align-items: flex-start;
        flex-direction: column;
        gap: 0.75rem;
    }
}
</style>
