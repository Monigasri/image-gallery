<template>
  <div class="gallery-container" @dragover.prevent @drop.prevent="handleDrop">
    <h2>🌿 Nature Gallery</h2>

    <!-- Search -->
    <input
      v-model="searchQuery"
      type="text"
      placeholder="Search by image name (e.g. image1)"
      class="search-box"
    />

    <!-- Favorites Toggle -->
    <button class="filter-btn" @click="toggleFavoritesView">
      {{ showFavoritesOnly ? "Show All" : "Show Favorites ⭐" }}
    </button>

    
<br><br><br><br>
    <!-- Gallery -->
    <div class="gallery">
      <div
        v-for="(image, index) in filteredImages"
        :key="index"
        class="gallery-item"
      >
        <img :src="image.src" :alt="image.alt" @click="selectImage(index)" />

        <!-- Delete -->
        <button class="delete-btn" @click="deleteImage(index)">Delete</button>

        <!-- Favorite -->
        <button class="star-btn" @click="toggleFavorite(image)">
          {{ isFavorite(image) ? "★" : "☆" }}
        </button>
      </div>
    </div>

    <!-- Lightbox -->
    <div v-if="selectedImageIndex !== null" class="lightbox">
      <!-- Prev -->
      <button @click="prevImage" class="nav-btn prev-btn">⟨</button>

      <img
        :src="selectedImage.src"
        :alt="selectedImage.alt"
        @wheel="zoomImage"
        :style="{ transform: 'scale(' + zoom + ')' }"
      />

      <!-- Next -->
      <button @click="nextImage" class="nav-btn next-btn">⟩</button>

      <!-- Close -->
      <button @click="closeLightbox" class="close-btn">X</button>

      <!-- Slideshow Button -->
      <div class="slideshow-controls">
        <button class="slideshow-btn" @click="toggleSlideshow">
          {{ isSlideshowPlaying ? "Stop Slideshow" : "Start Slideshow" }}
        </button>
      </div>
    </div>

    <!-- Restore Image -->
    <button
      v-if="deletedImages.length"
      class="restore-btn"
      @click="restoreImage"
    >
      Restore Last Deleted
    </button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      images: Array.from({ length: 6 }, (_, i) => ({
        src: `/images/Image${i + 1}.jpeg`, // ✅ Fixed string template
        alt: `Image${i + 1}`,              // ✅ Now a string
      })),
      deletedImages: [],
      favorites: [],
      selectedImageIndex: null,
      searchQuery: "",
      showFavoritesOnly: false,
      zoom: 1,
      isSlideshowPlaying: false,
      slideshowTimer: null,
    };
  },
  computed: {
    selectedImage() {
      return this.images[this.selectedImageIndex];
    },
    filteredImages() {
      let filtered = this.images;
      if (this.showFavoritesOnly) {
        filtered = filtered.filter((img) => this.isFavorite(img));
      }
      if (this.searchQuery.trim()) {
        const q = this.searchQuery.toLowerCase();
        filtered = filtered.filter((img) => img.alt.toLowerCase().includes(q));
      }
      return filtered;
    },
  },
  methods: {
    selectImage(index) {
      this.selectedImageIndex = index;
    },
    closeLightbox() {
      this.selectedImageIndex = null;
      this.stopSlideshow();
      this.zoom = 1;
    },
    prevImage() {
      this.selectedImageIndex =
        (this.selectedImageIndex - 1 + this.images.length) % this.images.length;
    },
    nextImage() {
      this.selectedImageIndex =
        (this.selectedImageIndex + 1) % this.images.length;
    },
    zoomImage(event) {
      this.zoom += event.deltaY * -0.001;
      this.zoom = Math.min(Math.max(1, this.zoom), 3);
    },
    deleteImage(index) {
      this.deletedImages.push(this.images.splice(index, 1)[0]);
    },
    restoreImage() {
      if (this.deletedImages.length) {
        this.images.push(this.deletedImages.pop());
      }
    },
    toggleFavorite(image) {
      const idx = this.favorites.indexOf(image);
      if (idx === -1) {
        this.favorites.push(image);
      } else {
        this.favorites.splice(idx, 1);
      }
    },
    isFavorite(image) {
      return this.favorites.includes(image);
    },
    toggleFavoritesView() {
      this.showFavoritesOnly = !this.showFavoritesOnly;
    },
    toggleSlideshow() {
      if (this.isSlideshowPlaying) {
        this.stopSlideshow();
      } else {
        this.startSlideshow();
      }
    },
    startSlideshow() {
      this.isSlideshowPlaying = true;
      this.slideshowTimer = setInterval(() => {
        this.nextImage();
      }, 2000);
    },
    stopSlideshow() {
      this.isSlideshowPlaying = false;
      clearInterval(this.slideshowTimer);
      this.slideshowTimer = null;
    },
    handleDrop(e) {
      const files = e.dataTransfer.files;
      for (let file of files) {
        const reader = new FileReader();
        reader.onload = (event) => {
          this.images.push({
            src: event.target.result,
            alt: file.name,
          });
        };
        reader.readAsDataURL(file);
      }
    },
  },
};
</script>


<style scoped>

.gallery-container {
  text-align: center;
  padding: 20px;
  background-color: #fafafa;
}

.search-box {
  padding: 8px;
  margin-bottom: 10px;
  width: 250px;
}

.filter-btn {
  margin: 10px;
  padding: 8px 12px;
  background: #ff9800;
  color: white;
  border: none;
  cursor: pointer;
  border-radius: 4px;
}

.drop-hint {
  font-style: italic;
  color: gray;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* Fixed 3 columns for better alignment */
  gap: 20px; /* More spacing between images */
  justify-items: center; /* Center images in grid cells */
}

.gallery-item {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 6px rgba(0,0,0,0.2);
}

.gallery-item img {
  width: 100%;
  height: 200px; /* Fixed height for uniformity */
  object-fit: cover; /* Ensures images fill area without distortion */
  cursor: pointer;
  display: block;
}

.delete-btn, .star-btn {
  position: absolute;
  bottom: 5px;
  padding: 5px 10px;
  border: none;
  cursor: pointer;
}

.delete-btn {
  left: 5px;
  background: #4caf50;
  color: white;
}

.star-btn {
  right: 5px;
  background: gold;
}

.lightbox {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.9);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 100;
}

.lightbox img {
  max-width: 80%;
  max-height: 80%;
  border-radius: 8px;
  transition: transform 0.2s;
}

.nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: #4caf50;
  border: none;
  color: white;
  padding: 12px;
  border-radius: 50%;
  font-size: 18px;
  cursor: pointer;
  z-index: 101;
}

.prev-btn {
  left: 30px;
}

.next-btn {
  right: 30px;
}

.close-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  background: red;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}

.slideshow-controls {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 101;
}

.slideshow-btn {
  background: #4caf50;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 20px;
  cursor: pointer;
}

.restore-btn {
  margin-top: 20px;
  background: #2196f3;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
}
</style>