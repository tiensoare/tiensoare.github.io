---
layout: page
title: lessons
permalink: /lessons/
description: Click on each video to watch the lessons
nav: true
nav_order: 4
display_categories: [data structures, algorithms]
---

<!-- pages/lessons.md - videos are listed in _data/lessons.yml. Keep this file ASCII-only. -->
<style>
  .lesson-video {
    position: relative;
    width: 100%;
    aspect-ratio: 16 / 9;
    overflow: hidden;
    background: #000;
    border-top-left-radius: inherit;
    border-top-right-radius: inherit;
  }
  .lesson-video iframe,
  .lesson-video .lesson-thumb {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    border: 0;
  }
  /* The thumbnail sits on top of the player but lets clicks through, so one click starts playback. */
  .lesson-video .lesson-thumb {
    object-fit: cover;
    pointer-events: none;
    transition: opacity 0.2s;
  }
  .lesson-video.playing .lesson-thumb {
    opacity: 0;
  }
  .lesson-title {
    padding: 0.5rem 0.75rem;
    font-size: 0.95rem;
    font-weight: 500;
    margin: 0;
  }
</style>

<div class="projects">
{% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_lessons = site.data.lessons | where: "category", category %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for lesson in categorized_lessons %}
    <div class="col">
      <div class="card h-100 hoverable">
        <div class="lesson-video" data-youtube="{{ lesson.youtube }}" data-title="{{ lesson.title | escape }}">
          <div class="lesson-player"></div>
          <img class="lesson-thumb" src="https://i.ytimg.com/vi/{{ lesson.youtube }}/hqdefault.jpg" alt="" loading="lazy">
        </div>
        <p class="lesson-title">{{ lesson.title }}</p>
      </div>
    </div>
    {% endfor %}
  </div>
{% endfor %}
</div>

<script>
  // Build a YouTube player under each thumbnail; hide the thumbnail once the video starts.
  window.onYouTubeIframeAPIReady = function () {
    document.querySelectorAll(".lesson-video").forEach(function (box) {
      new YT.Player(box.querySelector(".lesson-player"), {
        host: "https://www.youtube-nocookie.com",
        videoId: box.dataset.youtube,
        playerVars: { rel: 0, playsinline: 1 },
        events: {
          onReady: function (e) {
            e.target.getIframe().title = box.dataset.title;
          },
          onStateChange: function (e) {
            // 1 = playing, 3 = buffering
            if (e.data === 1 || e.data === 3) box.classList.add("playing");
          },
        },
      });
    });
  };
  var ytApi = document.createElement("script");
  ytApi.src = "https://www.youtube.com/iframe_api";
  document.head.appendChild(ytApi);
</script>
