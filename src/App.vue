
<script setup>
import { ref, computed, onMounted } from 'vue'
import LessonCard from './components/lessoncard.vue'

// API ADDRESS
// Render for the published website, localhost for development
const API_URL = import.meta.env.PROD
  ? 'https://brightpath-api-m00944544.onrender.com'
  : 'http://localhost:3000'

// LESSON INFORMATION
const lessons = ref([])
const loading = ref(true)
const loadError = ref('')

// Load lessons from Express and MongoDB
async function loadLessons() {
  loading.value = true
  loadError.value = ''

  try {
    const response = await fetch(`${API_URL}/lessons`)

    if (!response.ok) {
      throw new Error('Failed to load lessons')
    }

    const data = await response.json()

    if (!Array.isArray(data)) {
      throw new Error('Unexpected lesson response')
    }

    // Convert MongoDB fields into Vue fields

lessons.value = data.map(lesson => {
  const filename = lesson.topic
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-|-$/g, '')

  return {
    id: lesson._id,
    subject: lesson.topic,
    location: lesson.location,
    price: lesson.price,
    spaces: lesson.space,
    icon: lesson.icon,
    image: `${API_URL}/images/${filename}.svg`
  }
})


  } catch (error) {
    console.error('Error loading lessons:', error)

    loadError.value =
      'Could not load lessons. Please try again later.'

  } finally {
    loading.value = false
  }
}

// Load lessons when the website opens
onMounted(loadLessons)

// SHOPPING CART
const cart = ref([])
const showCart = ref(false)

// CUSTOMER INFORMATION
const customerName = ref('')
const customerEmail = ref('')
const customerPhone = ref('')
const customerAddress = ref('')
const customerCity = ref('')
const customerPostcode = ref('')
const customerCountry = ref('United Arab Emirates')
const studentName = ref('')

// BOOKING STATUS
const orderSubmitted = ref(false)
const submittingOrder = ref(false)
const checkoutError = ref('')

// Switch between catalogue and shopping cart
function toggleCart() {
  // After a completed booking, start with an empty cart
  if (showCart.value && orderSubmitted.value) {
    cart.value = []
    orderSubmitted.value = false
  }

  showCart.value = !showCart.value
}

// Add a lesson to the cart
function addToCart(lesson) {
  if (lesson.spaces > 0 && !submittingOrder.value) {
    cart.value.push(lesson.id)

    // Temporarily reduce the displayed spaces
    lesson.spaces--

    orderSubmitted.value = false
    checkoutError.value = ''
  }
}

// Remove a lesson from the cart
function removeFromCart(index) {
  if (orderSubmitted.value || submittingOrder.value) {
    return
  }

  const lessonId = cart.value[index]

  const lesson = lessons.value.find(
    lesson => lesson.id === lessonId
  )

  if (lesson) {
    lesson.spaces++
  }

  cart.value.splice(index, 1)
  checkoutError.value = ''
}

// Calculate shopping cart total
const cartTotal = computed(() => {
  return cart.value.reduce((total, lessonId) => {
    const lesson = lessons.value.find(
      lesson => lesson.id === lessonId
    )

    return total + (lesson ? lesson.price : 0)
  }, 0)
})

// CHECKOUT VALIDATION

// Parent name: letters and spaces
const validName = computed(() => {
  return /^[A-Za-z ]+$/.test(customerName.value.trim())
})

// Phone: numbers only
const validPhone = computed(() => {
  return /^[0-9]+$/.test(customerPhone.value.trim())
})

// Email format
const validEmail = computed(() => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(
    customerEmail.value.trim()
  )
})

// Address information
const validAddress = computed(() => {
  return customerAddress.value.trim() !== '' &&
         customerCity.value.trim() !== '' &&
         customerPostcode.value.trim() !== '' &&
         customerCountry.value !== ''
})

// Student name: letters and spaces
const validStudent = computed(() => {
  return /^[A-Za-z ]+$/.test(studentName.value.trim())
})

// Enable checkout only when everything is valid
const canCheckout = computed(() => {
  return validName.value &&
         validPhone.value &&
         validEmail.value &&
         validAddress.value &&
         validStudent.value &&
         cart.value.length > 0 &&
         !orderSubmitted.value &&
         !submittingOrder.value
})

// CHECKOUT
// Save the order through our Express API
async function checkout() {
  if (!canCheckout.value) {
    return
  }

  submittingOrder.value = true
  checkoutError.value = ''

  // Prepare the customer order
  const order = {
    name: customerName.value.trim(),
    phone: customerPhone.value.trim(),
    email: customerEmail.value.trim(),
    address: customerAddress.value.trim(),
    city: customerCity.value.trim(),
    postcode: customerPostcode.value.trim(),
    country: customerCountry.value,
    studentName: studentName.value.trim(),
    lessonIDs: [...cart.value],
    numberOfSpaces: cart.value.length
  }

  try {
    // Send the booking to Express
    const response = await fetch(`${API_URL}/orders`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(order)
    })

    // Read the server response
    const result = await response.json()

    if (!response.ok) {
      // Handle fully booked lessons
      if (response.status === 409) {
        cart.value = []

        checkoutError.value =
          'One or more lessons are fully booked. ' +
          'Please select your lessons again.'

        await loadLessons()
        return
      }

      throw new Error(
        result.message || 'Order could not be saved'
      )
    }

    // The backend has saved the order
    // and reduced lesson availability
    console.log('Booking confirmed:', result)

    orderSubmitted.value = true

    // Refresh available spaces from MongoDB
    await loadLessons()

  } catch (error) {
    console.error('Booking error:', error)

    checkoutError.value =
      'Unable to confirm the booking. ' +
      'Please check your connection and booking records ' +
      'before trying again.'

  } finally {
    submittingOrder.value = false
  }
}

// SEARCH AND SORTING

const sortBy = ref('subject')
const sortOrder = ref('asc')
const searchText = ref('')

// Filter and sort lessons
const sortedLessons = computed(() => {
  const search = searchText.value.toLowerCase().trim()

  // Filter lessons based on search
  const filtered = lessons.value.filter(lesson => {
    return (
      lesson.subject.toLowerCase().includes(search) ||
      lesson.location.toLowerCase().includes(search) ||
      String(lesson.price).includes(search) ||
      String(lesson.spaces).includes(search)
    )
  })

  // Sort filtered lessons
  return [...filtered].sort((a, b) => {
    let first = a[sortBy.value]
    let second = b[sortBy.value]

    if (typeof first === 'string') {
      first = first.toLowerCase()
      second = second.toLowerCase()
    }

    if (first < second) {
      return sortOrder.value === 'asc' ? -1 : 1
    }

    if (first > second) {
      return sortOrder.value === 'asc' ? 1 : -1
    }

    return 0
  })
})
</script>

<template>
  <!-- HEADER -->
  <header class="header">
    <h1>BrightPath Academy</h1>

    <button
      type="button"
      class="cart-button"
      :disabled="cart.length === 0 && !showCart"
      @click="toggleCart"
    >
      {{ showCart ? 'Back to Lessons' : `Cart (${cart.length})` }}
    </button>
  </header>

  <main class="container">

    <!-- SHOPPING CART PAGE -->
    <section v-if="showCart" class="cart-page">
      <h2>Your Shopping Cart</h2>
      <p>Review your selected lessons below.</p>

      <!-- CART ITEMS -->
      <div v-if="cart.length === 0 && !orderSubmitted">
        <p>Your cart is empty.</p>
      </div>

      <div
        v-for="(lessonId, index) in cart"
        :key="index"
        class="cart-item"
      >
        <div v-if="lessons.find(lesson => lesson.id === lessonId)">
          <h3>
            {{ lessons.find(lesson => lesson.id === lessonId).subject }}
          </h3>

          <p>
            {{ lessons.find(lesson => lesson.id === lessonId).location }}
          </p>

          <strong>
            AED {{ lessons.find(lesson => lesson.id === lessonId).price }}
          </strong>
        </div>

        <button
          type="button"
          class="remove-button"
          :disabled="orderSubmitted || submittingOrder"
          @click="removeFromCart(index)"
        >
          Remove
        </button>
      </div>

      <!-- CART TOTAL -->
      <div v-if="cart.length > 0" class="cart-total">
        <h3>Total</h3>
        <h2>AED {{ cartTotal }}</h2>
      </div>

      <!-- CHECKOUT FORM -->
      <div
        v-if="cart.length > 0 && !orderSubmitted"
        class="checkout-section"
      >
        <h2>Complete Your Booking</h2>
        <p>Please enter your information below.</p>

        <!-- PARENT INFORMATION -->
        <h3>Parent / Guardian Information</h3>

        <div class="form-group">
          <label for="customerName">Full Name *</label>
          <input
            id="customerName"
            v-model="customerName"
            type="text"
            placeholder="Enter your full name"
          />
        </div>

        <div class="form-group">
          <label for="customerEmail">Email Address *</label>
          <input
            id="customerEmail"
            v-model="customerEmail"
            type="email"
            placeholder="example@email.com"
          />
        </div>

        <div class="form-group">
          <label for="customerPhone">Phone Number *</label>
          <input
            id="customerPhone"
            v-model="customerPhone"
            type="tel"
            placeholder="Enter your phone number"
          />
        </div>

        <!-- ADDRESS INFORMATION -->
        <h3>Address Information</h3>

        <div class="form-group">
          <label for="customerAddress">Street Address *</label>
          <input
            id="customerAddress"
            v-model="customerAddress"
            type="text"
            placeholder="House number and street name"
          />
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="customerCity">City / Location *</label>
            <input
              id="customerCity"
              v-model="customerCity"
              type="text"
              placeholder="Enter your city"
            />
          </div>

          <div class="form-group">
            <label for="customerPostcode">Postcode *</label>
            <input
              id="customerPostcode"
              v-model="customerPostcode"
              type="text"
              placeholder="Enter postcode"
            />
          </div>
        </div>

        <div class="form-group">
          <label for="customerCountry">Country *</label>
          <select
            id="customerCountry"
            v-model="customerCountry"
          >
            <option value="United Arab Emirates">
              United Arab Emirates
            </option>
            <option value="United Kingdom">
              United Kingdom
            </option>
            <option value="Ireland">
              Ireland
            </option>
            <option value="Other">
              Other
            </option>
          </select>
        </div>

        <!-- STUDENT INFORMATION -->
        <h3>Student Information</h3>

        <div class="form-group">
          <label for="studentName">Student Full Name *</label>
          <input
            id="studentName"
            v-model="studentName"
            type="text"
            placeholder="Enter student's full name"
          />
        </div>

        <!-- CONFIRM BOOKING -->
        <button
          type="button"
          class="checkout-button"
          :disabled="!canCheckout"
          @click="checkout"
        >
          {{ submittingOrder ? 'Submitting...' : 'Confirm Booking' }}
        </button>

      </div>

      <!-- BOOKING SUCCESS MESSAGE -->
      <div
        v-if="orderSubmitted"
        class="success-message"
        role="status"
      >
        <h3>Booking Confirmed!</h3>
        <p>
          Your order has been saved.
        </p>
        <p>
          The available lesson spaces have also been updated.
        </p>
        <p>
          Thank you for choosing BrightPath Academy!
        </p>
      </div>

      <!-- BOOKING ERROR MESSAGE -->
      <p
        v-if="checkoutError"
        class="error-message"
        role="alert"
      >
        {{ checkoutError }}
      </p>

    </section>

    <!-- LESSON CATALOGUE -->
    <section v-else>

      <!-- INTRO -->
      <section class="intro">
        <p class="eyebrow">EXPLORE & LEARN</p>

        <h2>
          Discover your next adventure in learning.
        </h2>

        <p>
          Find exciting after-school activities for young minds.
        </p>
      </section>

      <h2>Explore Our Lessons</h2>

      <!-- LOADING MESSAGE -->
      <p v-if="loading" class="loading-message" role="status">
        Loading lessons...
      </p>

      <!-- ERROR MESSAGE -->
      <div
        v-if="loadError"
        class="error-message"
        role="alert"
      >
        <p>{{ loadError }}</p>

        <button
          type="button"
          class="retry-button"
          @click="loadLessons"
        >
          Try Again
        </button>
      </div>

      <!-- SEARCH BAR -->
      <div class="search-box">
        <span class="search-icon">⌕</span>

        <input
          v-model="searchText"
          type="search"
          placeholder="Search lessons, locations, prices..."
          aria-label="Search lessons"
        />
      </div>

      <!-- SEARCH RESULTS COUNT -->
      <p
        v-if="!loading && !loadError"
        class="results-count"
      >
        Showing {{ sortedLessons.length }} lessons
      </p>

      <!-- SORTING CONTROLS -->
      <div class="sort-controls">
        <label for="sortBy">Sort by:</label>

        <select id="sortBy" v-model="sortBy">
          <option value="subject">Subject</option>
          <option value="location">Location</option>
          <option value="price">Price</option>
          <option value="spaces">Available Spaces</option>
        </select>

        <select
          v-model="sortOrder"
          aria-label="Sort direction"
        >
          <option value="asc">Ascending</option>
          <option value="desc">Descending</option>
        </select>
      </div>

      <!-- NO SEARCH RESULTS -->
      <div
        v-if="!loading && !loadError && sortedLessons.length === 0"
        class="no-results"
      >
        <p>No lessons found.</p>

        <button
          type="button"
          @click="searchText = ''"
        >
          Clear Search
        </button>
      </div>

      <!-- LESSON CARDS -->
      <div
        v-if="!loading && !loadError"
        class="lesson-grid"
      >
        <LessonCard
          v-for="lesson in sortedLessons"
          :key="lesson.id"
          :lesson="lesson"
          @add-to-cart="addToCart"
        />
      </div>

    </section>

  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f8f7f3;
  color: #172b45;
}

/* HEADER */

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  padding: 20px 8%;
  background: white;
  border-bottom: 1px solid #e5e7eb;
}

.header h1 {
  font-size: 22px;
}

/* MAIN LAYOUT */

.container {
  max-width: 1100px;
  margin: 65px auto;
  padding: 0 24px;
}

.intro {
  margin-bottom: 50px;
}

.eyebrow {
  color: #c57835;
  font-weight: bold;
  letter-spacing: 2px;
}

.intro h2 {
  font-size: clamp(28px, 4vw, 44px);
  max-width: 650px;
}

.intro p {
  color: #64748b;
}

/* LESSON GRID */

.lesson-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
  margin-top: 25px;
}

/* SEARCH BAR */

.search-box {
  display: flex;
  align-items: center;
  gap: 12px;
  background: white;
  border: 1px solid #dce2e8;
  border-radius: 12px;
  padding: 0 16px;
  margin-top: 25px;
}

.search-box:focus-within {
  border-color: #c57835;
}

.search-icon {
  font-size: 26px;
  color: #64748b;
}

.search-box input {
  width: 100%;
  padding: 17px 0;
  border: none;
  outline: none;
  background: transparent;
  color: #172b45;
  font-size: 15px;
}

.results-count {
  margin-top: 14px;
  color: #64748b;
  font-size: 14px;
}

/* NO SEARCH RESULTS */

.no-results {
  text-align: center;
  padding: 45px 20px;
  background: white;
  border-radius: 12px;
  margin-top: 20px;
}

.no-results p {
  color: #64748b;
  font-size: 17px;
}

.no-results button {
  background: #172b45;
  color: white;
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

/* SORTING */

.sort-controls {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 25px 0;
  flex-wrap: wrap;
}

.sort-controls label {
  font-weight: bold;
}

.sort-controls select {
  padding: 12px 16px;
  border: 1px solid #dce2e8;
  border-radius: 8px;
  background: white;
  color: #172b45;
  font-size: 14px;
  cursor: pointer;
}

.sort-controls select:focus {
  outline: 2px solid #c57835;
}

/* CART BUTTON */

.cart-button {
  background: #172b45;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 8px;
  cursor: pointer;
}

.cart-button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* CART PAGE */

.cart-page {
  max-width: 800px;
  margin: 0 auto;
}

.cart-page h2 {
  color: #172b45;
}

.cart-page > p {
  color: #64748b;
  margin-bottom: 30px;
}

/* CART ITEMS */

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  background: white;
  padding: 22px;
  margin-bottom: 15px;
  border: 1px solid #e8e8e8;
  border-radius: 12px;
}

.cart-item h3 {
  margin: 0 0 8px;
}

.cart-item p {
  color: #64748b;
}

/* REMOVE BUTTON */

.remove-button {
  background: #fff0ed;
  color: #bc4235;
  border: none;
  border-radius: 8px;
  padding: 10px 16px;
  cursor: pointer;
}

.remove-button:hover {
  background: #ffe0d9;
}

.remove-button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* CART TOTAL */

.cart-total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 25px;
  padding: 20px 0;
  border-top: 1px solid #dce2e8;
}

/* CHECKOUT FORM */

.checkout-section {
  background: white;
  padding: 30px;
  border: 1px solid #e8e8e8;
  border-radius: 16px;
  margin-top: 30px;
}

.checkout-section h2 {
  margin-top: 0;
}

.checkout-section > p {
  color: #64748b;
}

.checkout-section h3 {
  color: #172b45;
  font-size: 18px;
  margin-top: 30px;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 1px solid #e8e8e8;
}

/* FORM FIELDS */

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.form-group label {
  font-weight: bold;
  margin-bottom: 8px;
}

.form-group input,
.form-group select {
  width: 100%;
  padding: 14px;
  border: 1px solid #dce2e8;
  border-radius: 8px;
  font-size: 15px;
  background: white;
  color: #172b45;
}

.form-group input:focus,
.form-group select:focus {
  outline: 2px solid #c57835;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

/* CHECKOUT BUTTON */

.checkout-button {
  width: 100%;
  background: #172b45;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 15px;
  font-size: 16px;
  cursor: pointer;
}

.checkout-button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* CONFIRMATION MESSAGE */

.success-message {
  margin-top: 20px;
  padding: 20px;
  background: #e8f7ef;
  color: #23745b;
  border-radius: 8px;
}

.success-message h3 {
  margin-top: 0;
}

/* LOADING AND ERROR MESSAGES */

.loading-message {
  color: #64748b;
  padding: 15px 0;
}

.error-message {
  background: #fff0ed;
  color: #bc4235;
  padding: 15px;
  border-radius: 8px;
  margin-top: 20px;
}

.retry-button {
  background: #172b45;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 10px 18px;
  cursor: pointer;
}

/* RESPONSIVE DESIGN */

@media (max-width: 800px) {
  .lesson-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 600px) {
  .lesson-grid {
    grid-template-columns: 1fr;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .cart-item {
    flex-wrap: wrap;
  }

  .checkout-section {
    padding: 20px;
  }

  .header {
    padding: 16px 5%;
  }

  .header h1 {
    font-size: 19px;
  }

  .container {
    margin-top: 35px;
  }
}
</style>
