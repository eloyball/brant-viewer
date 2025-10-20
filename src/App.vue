<script setup>
import { ref, reactive, computed } from 'vue';
import { Splitpanes, Pane } from 'splitpanes';
import 'splitpanes/dist/splitpanes.css';

// 1. NEW STATE: For tracking header visibility
const isHeaderHidden = ref(false);

// Function to toggle the header state
function toggleHeader() {
  isHeaderHidden.value = !isHeaderHidden.value;
}

// Use `reactive` to hold the URLs. Any change to these properties
// will automatically trigger updates in the template.
const urls = reactive({
  url1: 'https://www.wikipedia.org/',
  url2: 'https://archive.org/',
  url3: 'https://www.w3.org/',
  url4: 'https://developer.mozilla.org/',
});

// 2. COMPUTED PROPERTIES (for data transformation)
// This is a cleaner way to ensure URLs are properly formatted without
// complex logic in the template. It's automatically re-calculated
// whenever the `urls` object changes.
const computedUrls = computed(() => {
  const formatUrl = (url) => {
    if (!url) return 'about:blank';
    return url.startsWith('http') ? url : `https://${url}`;
  };

  return {
    url1: formatUrl(urls.url1),
    url2: formatUrl(urls.url2),
    url3: formatUrl(urls.url3),
    url4: formatUrl(urls.url4),
  };
});
</script>

<template>
  <div id="app-container" :class="{ 'header-hidden': isHeaderHidden }">
    
    <div class="header-wrapper">
      <header class="controls">
        <input type="url" v-model.lazy="urls.url1" placeholder="Enter URL 1" />
        <input type="url" v-model.lazy="urls.url2" placeholder="Enter URL 2" />
        <input type="url" v-model.lazy="urls.url3" placeholder="Enter URL 3" />
        <input type="url" v-model.lazy="urls.url4" placeholder="Enter URL 4" />
      </header>
      
      <button @click="toggleHeader" class="toggle-button" title="Toggle Header">
        <svg v-if="isHeaderHidden" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M7.41 8.59L12 13.17l4.59-4.58L18 10l-6 6-6-6 1.41-1.41z"/></svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M7.41 15.41L12 10.83l4.59 4.58L18 14l-6-6-6 6 1.41 1.41z"/></svg>
      </button>
    </div>

    <splitpanes class="default-theme main-content" horizontal>
      <pane>
        <splitpanes>
          <pane>
            <iframe :src="computedUrls.url1"></iframe>
          </pane>
          <pane>
            <iframe :src="computedUrls.url2"></iframe>
          </pane>
        </splitpanes>
      </pane>
      <pane>
        <splitpanes>
          <pane>
            <iframe :src="computedUrls.url3"></iframe>
          </pane>
          <pane>
            <iframe :src="computedUrls.url4"></iframe>
          </pane>
        </splitpanes>
      </pane>
    </splitpanes>
  </div>
</template>

<style>
/* === DARK THEME STYLES === */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  font-family: sans-serif;
  overflow: hidden;
  background-color: #121212;
  color: #e0e0e0;
}

#app-container {
  height: 100vh;
}

/* 1. Make the WRAPPER the single floating element. */
.header-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 10;
  transition: transform 0.3s ease-in-out;
  transform: translateY(0);
}

/* 2. Animate the ENTIRE WRAPPER up by the height of the controls. */
/* The controls section is approx 50px high (padding + input). */
#app-container.header-hidden .header-wrapper {
  transform: translateY(-50px);
}

/* 3. Simplify the controls; they are now just a normal part of the wrapper. */
.controls {
  display: flex;
  padding: 10px;
  gap: 10px;
  background-color: #1e1e1e;
  border-bottom: 1px solid #333;
}

/* Dark input styling */
.controls input {
  flex-grow: 1;
  padding: 8px;
  border: 1px solid #444; /* Subtle border */
  border-radius: 4px;
  background-color: #2c2c2c; /* Brighter dark for inputs */
  color: #e0e0e0; /* Light text for input */
  font-size: 14px;
}
.controls input:focus {
  outline: none;
  border-color: #007bff;
}

/* 4. Position the button RELATIVE TO THE WRAPPER, not the viewport. */
.toggle-button {
  position: absolute; /* Relative to header-wrapper */
  top: 100%; /* Place it right at the bottom of the controls */
  left: 50%;
  transform: translateX(-50%);
  background-color: #1e1e1e;
  border: 1px solid #444;
  border-top: none;
  border-radius: 0 0 8px 8px;
  padding: 2px 10px;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.3s ease-in-out;
}

.toggle-button svg {
  width: 24px;
  height: 24px;
  fill: #e0e0e0;
  display: block;
}

/* 1. Show when hovering the general header area */
.header-wrapper:hover .toggle-button {
  opacity: 1;
}
/* 2. Force it to be visible when the header is open */
#app-container:not(.header-hidden) .toggle-button {
  opacity: 1;
}

/* The main content area needs padding to not be hidden by the fixed header */
.main-content {
  height: 100%;
  box-sizing: border-box;
}

/* Make iframes fill their pane */
.splitpanes__pane iframe {
  width: 100%;
  height: 100%;
  border: none;
  background-color: #121212; /* Match background while loading */
}

/* Dark theme for the resizable gutter */
.splitpanes__splitter {
  background-color: #1e1e1e;
  border-left: 1px solid #444;
  border-right: 1px solid #444;
}
.splitpanes--horizontal > .splitpanes__splitter {
  border-top: 1px solid #444;
  border-bottom: 1px solid #444;
  border-left: none;
  border-right: none;
}

/* 1. Added inset shadow to each pane for a bit of depth */
.splitpanes__pane {
  box-shadow: 0 0 5px rgba(0, 0, 0, .2) inset;
}

/* Make iframes fill their pane */
.splitpanes__pane iframe {
  width: 100%; height: 100%; border: none; background-color: #121212;
}

/* 2. Replaced the old splitter style with the new gradient theme */
.splitpanes--vertical > .splitpanes__splitter {
  min-width: 6px;
  background: linear-gradient(90deg, #444, #111); /* Adjusted for dark theme */
}
.splitpanes--horizontal > .splitpanes__splitter {
  min-height: 6px;
  background: linear-gradient(0deg, #444, #111); /* Adjusted for dark theme */
}
</style>