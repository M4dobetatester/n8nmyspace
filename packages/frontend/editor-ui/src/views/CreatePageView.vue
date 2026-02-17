<script setup lang="ts">
import { computed, ref } from 'vue';

type Idea = {
	id: number;
	title: string;
	description: string;
	accentColor: string;
};

const title = ref('Mi nueva idea');
const description = ref('Describe aquí qué quieres construir y cómo debería verse.');
const accentColor = ref('#ff6d5a');
const buttonText = ref('Comenzar ahora');
const badgeText = ref('Preview editable');
const ideas = ref<Idea[]>([]);

const canCreate = computed(
	() => title.value.trim().length > 0 && description.value.trim().length > 0,
);

const previewStyle = computed(() => ({
	'--preview-accent': accentColor.value,
}));

function createIdea() {
	if (!canCreate.value) return;

	ideas.value.unshift({
		id: Date.now(),
		title: title.value.trim(),
		description: description.value.trim(),
		accentColor: accentColor.value,
	});
}
</script>

<template>
	<section :class="$style.wrapper">
		<header :class="$style.header">
			<h1 :class="$style.title">Constructor con preview en vivo</h1>
			<p :class="$style.subtitle">
				Modifica contenido y estilo desde el entorno y mira inmediatamente el resultado.
			</p>
		</header>

		<div :class="$style.grid">
			<form :class="$style.form" @submit.prevent="createIdea">
				<h2 :class="$style.sectionTitle">Configuración</h2>

				<label :class="$style.label" for="idea-title">Título</label>
				<input
					id="idea-title"
					v-model="title"
					:class="$style.input"
					type="text"
					placeholder="Ej. Landing para mi proyecto"
				/>

				<label :class="$style.label" for="idea-description">Descripción</label>
				<textarea
					id="idea-description"
					v-model="description"
					:class="$style.textarea"
					rows="4"
					placeholder="Describe tu página"
				/>

				<label :class="$style.label" for="idea-badge">Etiqueta</label>
				<input
					id="idea-badge"
					v-model="badgeText"
					:class="$style.input"
					type="text"
					placeholder="Ej. Nuevo"
				/>

				<label :class="$style.label" for="idea-button">Texto del botón</label>
				<input
					id="idea-button"
					v-model="buttonText"
					:class="$style.input"
					type="text"
					placeholder="Ej. Crear"
				/>

				<label :class="$style.label" for="idea-color">Color de acento</label>
				<div :class="$style.colorField">
					<input id="idea-color" v-model="accentColor" :class="$style.color" type="color" />
					<input v-model="accentColor" :class="$style.input" type="text" />
				</div>

				<button :class="$style.button" :disabled="!canCreate" type="submit">Guardar bloque</button>
			</form>

			<article :class="$style.preview" :style="previewStyle">
				<span :class="$style.badge">{{ badgeText || 'Sin etiqueta' }}</span>
				<h2 :class="$style.previewTitle">{{ title || 'Título de ejemplo' }}</h2>
				<p :class="$style.previewDescription">
					{{ description || 'Aquí se mostrará la descripción que escribas.' }}
				</p>
				<button :class="$style.previewButton" type="button">{{ buttonText || 'Acción' }}</button>
			</article>
		</div>

		<ul v-if="ideas.length > 0" :class="$style.list">
			<li v-for="idea in ideas" :key="idea.id" :class="$style.card">
				<span :class="$style.savedDot" :style="{ backgroundColor: idea.accentColor }" />
				<div>
					<h3 :class="$style.cardTitle">{{ idea.title }}</h3>
					<p :class="$style.cardDescription">{{ idea.description }}</p>
				</div>
			</li>
		</ul>
	</section>
</template>

<style module lang="scss">
.wrapper {
	max-width: 1100px;
	margin: var(--spacing-xl) auto;
	padding: 0 var(--spacing-s) var(--spacing-xl);
}

.header {
	margin-bottom: var(--spacing-l);
}

.title {
	font-size: var(--font-size-2xl);
	line-height: var(--font-line-height-regular);
	margin: 0;
}

.subtitle {
	color: var(--color-text-light);
	margin: var(--spacing-xs) 0 0;
}

.grid {
	display: grid;
	grid-template-columns: minmax(320px, 1fr) minmax(320px, 1fr);
	gap: var(--spacing-m);
}

.form,
.preview {
	padding: var(--spacing-m);
	border: 1px solid var(--color-foreground-base);
	border-radius: var(--border-radius-large);
	background: var(--color-background-light);
}

.form {
	display: flex;
	flex-direction: column;
	gap: var(--spacing-xs);
}

.sectionTitle {
	margin: 0 0 var(--spacing-xs);
	font-size: var(--font-size-l);
}

.label {
	font-weight: var(--font-weight-bold);
}

.input,
.textarea {
	padding: var(--spacing-2xs);
	font-size: var(--font-size-s);
	border: 1px solid var(--color-foreground-base);
	border-radius: var(--border-radius-base);
	background: var(--color-background-xlight);
}

.colorField {
	display: grid;
	grid-template-columns: auto 1fr;
	gap: var(--spacing-2xs);
}

.color {
	width: 44px;
	height: 38px;
	padding: 0;
	border: 1px solid var(--color-foreground-base);
	border-radius: var(--border-radius-base);
	background: transparent;
}

.button {
	align-self: flex-start;
	margin-top: var(--spacing-xs);
	padding: var(--spacing-2xs) var(--spacing-m);
	border: 0;
	border-radius: var(--border-radius-base);
	color: var(--color-text-xlight);
	font-weight: var(--font-weight-bold);
	background: var(--color-primary);
	cursor: pointer;

	&:disabled {
		opacity: 0.6;
		cursor: not-allowed;
	}
}

.preview {
	--preview-accent: var(--color-primary);
	display: flex;
	flex-direction: column;
	gap: var(--spacing-s);
	justify-content: center;
	background: linear-gradient(
		150deg,
		color-mix(in srgb, var(--preview-accent) 14%, var(--color-background-light)) 0%,
		var(--color-background-light) 85%
	);
}

.badge {
	align-self: flex-start;
	padding: var(--spacing-4xs) var(--spacing-2xs);
	border-radius: var(--border-radius-xlarge);
	font-size: var(--font-size-xs);
	font-weight: var(--font-weight-bold);
	color: var(--preview-accent);
	background: color-mix(in srgb, var(--preview-accent) 15%, transparent);
}

.previewTitle {
	margin: 0;
	font-size: var(--font-size-2xl);
}

.previewDescription {
	margin: 0;
	color: var(--color-text-base);
}

.previewButton {
	align-self: flex-start;
	padding: var(--spacing-2xs) var(--spacing-m);
	border: 0;
	border-radius: var(--border-radius-base);
	font-weight: var(--font-weight-bold);
	color: var(--color-text-xlight);
	background: var(--preview-accent);
}

.list {
	display: grid;
	gap: var(--spacing-s);
	list-style: none;
	padding: 0;
	margin: var(--spacing-l) 0 0;
}

.card {
	display: flex;
	align-items: flex-start;
	gap: var(--spacing-xs);
	padding: var(--spacing-s);
	border: 1px solid var(--color-foreground-base);
	border-radius: var(--border-radius-large);
	background: var(--color-background-light);
}

.savedDot {
	flex: 0 0 12px;
	height: 12px;
	margin-top: 6px;
	border-radius: 50%;
}

.cardTitle {
	margin: 0;
	font-size: var(--font-size-l);
}

.cardDescription {
	margin: var(--spacing-4xs) 0 0;
	color: var(--color-text-base);
}

@media (max-width: 900px) {
	.grid {
		grid-template-columns: 1fr;
	}
}
</style>
