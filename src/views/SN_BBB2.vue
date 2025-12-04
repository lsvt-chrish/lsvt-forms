<script setup>
import { reactive, onMounted } from "vue";
import axios from "axios";
import BaseInput from "@/components/BaseInput.vue";

const api_key = import.meta.env.VITE_SN_BBB_API_KEY;
const api_secret = import.meta.env.VITE_SN_BBB_API_SECRET;

const fields = reactive({
  user: {
    firstName: { value: "", error: false, msg: "required" },
    lastName: { value: "", error: false, msg: "required" },
    email: { value: "", error: false, msg: "required" },
    phone: { value: "", error: false, msg: "required" },
    companyName: { value: "", error: false, msg: "required" },
  },
});

const loading = reactive({ isLoading: false, message: "" });
let errorCount = 0;
let usernameAvailable = false;

let checkUsernameAvailability = (username) => {
  console.log("Checking username availability for:", username);

  return axios
    .get(
      "https://webservices.lightspeedvt.net/REST/V1/users/userNameAvailability",
      {
        params: { username: username },
        headers: {
          Accept: "application/json",
          Authorization: `Basic ${btoa(`${api_key}:${api_secret}`)}`,
        },
      }
    )
    .then(function (res) {
      console.log("Username availability response:", res.data);
      return res.data;
    })
    .catch(function (error) {
      console.error("Error checking username availability:", error);
      return true; // Assume available if there's an error
    });
};

const handleEmailBlur = async () => {
  const email = fields.user.email.value.trim();

  if (!email || email === "") {
    fields.user.email.error = true;
    fields.user.email.msg = "Email is required";
    return;
  }

  if (!validEmail(email)) {
    fields.user.email.error = true;
    fields.user.email.msg = "Please enter a valid email address";
    return;
  }

  try {
    usernameAvailable = await checkUsernameAvailability(email);

    if (!usernameAvailable) {
      fields.user.email.error = true;
      fields.user.email.msg = "This email is already taken as a username";
    } else {
      fields.user.email.error = false;
      fields.user.email.msg = "required";
    }
  } catch (error) {
    console.error("Error checking username availability:", error);
    fields.user.email.error = true;
    fields.user.email.msg = "Error checking username availability";
  }
};

const handlePhoneBlur = () => {
  const phone = fields.user.phone.value.trim();

  if (!phone || phone === "") {
    fields.user.phone.error = true;
    fields.user.phone.msg = "Phone number is required";
    return;
  }

  if (!validPhone(phone)) {
    fields.user.phone.error = true;
    fields.user.phone.msg =
      "Please enter a valid phone number (e.g., 555-123-4567)";
    return;
  }

  fields.user.phone.error = false;
  fields.user.phone.msg = "required";
};

const handleLastNameBlur = () => {
  const lastName = fields.user.lastName.value.trim();

  if (!lastName || lastName === "") {
    fields.user.lastName.error = true;
    fields.user.lastName.msg = "Last name is required";
    return;
  }

  fields.user.lastName.error = false;
  fields.user.lastName.msg = "required";
};

const handleCompanyNameBlur = () => {
  const companyName = fields.user.companyName.value.trim();

  if (!companyName || companyName === "") {
    fields.user.companyName.error = true;
    fields.user.companyName.msg = "Company name is required";
    return;
  }

  fields.user.companyName.error = false;
  fields.user.companyName.msg = "required";
};

const handleFirstNameBlur = () => {
  const firstName = fields.user.firstName.value.trim();

  if (!firstName || firstName === "") {
    fields.user.firstName.error = true;
    fields.user.firstName.msg = "First name is required";
    return;
  }

  fields.user.firstName.error = false;
  fields.user.firstName.msg = "required";
};

function validEmail(email) {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

function validPhone(phone) {
  const cleaned = phone.replace(/\D/g, "");

  if (cleaned.length === 10) {
    return true;
  } else if (cleaned.length === 11 && cleaned.startsWith("1")) {
    return true;
  }

  return false;
}

const submit = () => {
  errorCount = 0;

  // Validate inputs
  for (let subField in fields.user) {
    if (fields.user[subField].value == "") {
      fields.user[subField].error = true;
      errorCount += 1;
    } else if (
      subField == "email" &&
      !validEmail(fields.user[subField].value)
    ) {
      fields.user[subField].error = true;
      fields.user[subField].msg = "Please enter a valid email address";
      errorCount += 1;
    } else if (subField == "email" && !usernameAvailable) {
      fields.user[subField].error = true;
      fields.user[subField].msg = "This email is already taken as a username";
      errorCount += 1;
    } else if (
      subField == "phone" &&
      !validPhone(fields.user[subField].value)
    ) {
      fields.user[subField].error = true;
      fields.user[subField].msg = "Please enter a valid phone number";
      errorCount += 1;
    } else {
      fields.user[subField].error = false;
    }
  }

  // Submit form if inputs are valid
  if (errorCount == 0) {
    createAccount();
  }
};

const createAccount = async () => {
  loading.isLoading = true;
  loading.message = "Creating your account...";

  try {
    // Step 1: Create location
    const locationData = {
      name: fields.user.companyName.value,
      phone: fields.user.phone.value,
      sourceLocationId: 221770,
      address: "",
      city: "",
      state: "",
      zip: "",
      country: "US",
    };

    console.log("Creating location...");
    const locationResponse = await axios.post(
      "https://webservices.lightspeedvt.net/REST/V1/locations",
      locationData,
      {
        headers: {
          Accept: "application/json",
          "Content-Type": "application/json",
          Authorization: `Basic ${btoa(`${api_key}:${api_secret}`)}`,
        },
      }
    );

    if (!locationResponse.data?.locationId) {
      throw new Error("Failed to create location");
    }

    console.log("Location created:", locationResponse.data.locationId);

    // Step 2: Create user
    const userData = {
      firstName: fields.user.firstName.value,
      lastName: fields.user.lastName.value,
      email: fields.user.email.value,
      phone: fields.user.phone.value,
      username: fields.user.email.value,
      password: fields.user.email.value,
      locationId: locationResponse.data.locationId,
      accessLevel: 4,
      forcePasswordUpdate: true,
      contentRole: [36543],
      manageUsers: true,
    };

    console.log("Creating user...");
    const userResponse = await axios.post(
      "https://webservices.lightspeedvt.net/REST/V1/users",
      userData,
      {
        headers: {
          Accept: "application/json",
          "Content-Type": "application/json",
          Authorization: `Basic ${btoa(`${api_key}:${api_secret}`)}`,
        },
      }
    );

    if (!userResponse.data?.userId) {
      throw new Error("Failed to create user");
    }

    console.log("User created:", userResponse.data.userId);

    // Step 3: Get SSO link and redirect
    await getSSOLink(userResponse.data.userId);
  } catch (error) {
    console.error("Error creating account:", error);
    loading.isLoading = false;
    alert(`Error creating account: ${error.message}`);
  }
};

const getSSOLink = async (userId) => {
  loading.message = "Generating login link...";

  try {
    console.log("=== SSO LINK GENERATION DEBUG ===");
    console.log("Getting SSO link for user:", userId);
    console.log("API Key exists:", !!api_key);
    console.log("API Secret exists:", !!api_secret);

    const response = await axios.get(
      `https://webservices.lightspeedvt.net/REST/V1/users/${userId}/login`,
      {
        headers: {
          Accept: "application/json",
          Authorization: `Basic ${btoa(`${api_key}:${api_secret}`)}`,
        },
      }
    );

    console.log("=== SSO API RESPONSE DEBUG ===");
    console.log("Response status:", response.status);
    console.log("Response data type:", typeof response.data);
    console.log("Response data:", response.data);
    console.log(
      "Response data keys (if object):",
      typeof response.data === "object" ? Object.keys(response.data) : "N/A"
    );

    // Try multiple ways to extract the URL
    let ssoUrl = null;

    if (typeof response.data === "string") {
      console.log("Response is a string - using directly");
      ssoUrl = response.data;
    } else if (response.data && response.data.url) {
      console.log("Response has url property - using response.data.url");
      ssoUrl = response.data.url;
    } else if (response.data && response.data.loginUrl) {
      console.log(
        "Response has loginUrl property - using response.data.loginUrl"
      );
      ssoUrl = response.data.loginUrl;
    } else if (response.data && response.data.ssoUrl) {
      console.log("Response has ssoUrl property - using response.data.ssoUrl");
      ssoUrl = response.data.ssoUrl;
    }

    console.log("=== REDIRECTION DEBUG ===");
    console.log("Extracted SSO URL:", ssoUrl);

    if (ssoUrl && ssoUrl.trim() !== "") {
      console.log("✅ Valid SSO URL found, attempting redirection...");
      console.log("Redirecting to:", ssoUrl);

      // Reset loading state before redirect
      loading.isLoading = false;
      loading.message = "Redirecting...";

      // Add a small delay to ensure console logs are visible and loading state updates
      setTimeout(() => {
        console.log("🚀 EXECUTING REDIRECT NOW");
        window.location.href = ssoUrl;
      }, 200);
    } else {
      console.error("❌ No valid SSO URL found in response");
      console.log(
        "Full response object:",
        JSON.stringify(response.data, null, 2)
      );
      throw new Error("No valid SSO URL found in response");
    }
  } catch (error) {
    console.error("=== SSO ERROR DEBUG ===");
    console.error("Error getting SSO link:", error);
    console.error("Error response:", error.response?.data);
    console.error("Error status:", error.response?.status);
    loading.isLoading = false;

    // Show an alert with the error for debugging
    alert(`SSO Error: ${error.message}\nCheck console for details`);

    // Fallback to thank you page
    console.log("Redirecting to fallback page...");
    window.location.href = "https://lightspeedvt.com/bbb-ty/";
  }
};
</script>

<template>
  <div class="topBanner position-absolute top-0 start-0 w-100 text-center">
    <span>Limited Time: Available Only to BBB of Souther Nevada Members</span>
  </div>
  <div class="m-4">
    <form @submit.prevent>
      <div class="container mx-auto d-flex flex-column">
        <!-- Header with Logos -->
        <div class="text-center mt-5 mb-4">
          <div
            class="d-flex justify-content-center align-items-center gap-4 mb-5"
          >
            <img
              class="logoLSVT"
              src="https://lightspeedvt.com/wp-content/uploads/2023/06/LSVT-Main-Logo.svg"
              alt="LightSpeed VT Logo"
            />
            <img
              class="logoBBB"
              src="https://lightspeedvt.com/wp-content/uploads/2025/08/logo_BBB.png"
              alt="Better Business Bureau Logo"
            />
          </div>
          <h4 class="fs-2 capitalize">Start Your Free 90-Day Trial!</h4>
          <div class="col-lg-8 mx-auto">
            <span>
              As a BBB of Southern Nevada member, enjoy full access to premium
              training in Sales, Customer Service, Employee Development, HR, and
              Compliance, valued at over $15,000.
            </span>
            <br />
            <strong><em>No credit card required.</em></strong>
            <br /><br />
            <span>
              Complete the form below and start today with your complimentary
              onboarding call.
            </span>
          </div>
        </div>
        <div class="row d-flex flex-column">
          <div class="mb-4">
            <div
              class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative shadow-sm"
            >
              <!-- <div class="d-flex justify-content-center">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Start Your Free 90-Day Trial!</span></strong>
                            </div> -->
              <div class="row justify-content-center">
                <div class="col col-lg-5">
                  <div class="form-group mb-3">
                    <BaseInput
                      type="text"
                      class="form-control"
                      id="first_name"
                      label="First Name"
                      required
                      v-model="fields.user.firstName.value"
                      @blur="handleFirstNameBlur"
                    />
                    <span
                      v-show="fields.user.firstName.error"
                      class="text-danger"
                      >{{ fields.user.firstName.msg }}</span
                    >
                  </div>
                </div>
                <div class="col col-lg-5">
                  <div class="form-group mb-3">
                    <BaseInput
                      type="text"
                      class="form-control"
                      id="last_name"
                      label="Last Name"
                      required
                      v-model="fields.user.lastName.value"
                      @blur="handleLastNameBlur"
                    />
                    <span
                      v-show="fields.user.lastName.error"
                      class="text-danger"
                      >{{ fields.user.lastName.msg }}</span
                    >
                  </div>
                </div>
              </div>
              <div class="row justify-content-center">
                <div class="col-lg-5">
                  <div class="form-group mb-3">
                    <BaseInput
                      type="email"
                      class="form-control"
                      id="user_email"
                      label="Email (This will be your username)"
                      required
                      v-model="fields.user.email.value"
                      @blur="handleEmailBlur"
                    />
                    <span
                      v-show="fields.user.email.error"
                      class="text-danger"
                      >{{ fields.user.email.msg }}</span
                    >
                  </div>
                </div>
                <div class="col-lg-5">
                  <div class="form-group mb-3">
                    <BaseInput
                      type="tel"
                      class="form-control"
                      id="user_phone"
                      label="Phone Number"
                      required
                      v-model="fields.user.phone.value"
                      @blur="handlePhoneBlur"
                      placeholder="(555) 123-4567"
                    />
                    <span
                      v-show="fields.user.phone.error"
                      class="text-danger"
                      >{{ fields.user.phone.msg }}</span
                    >
                  </div>
                </div>
              </div>
              <div class="row justify-content-center">
                <div class="col-lg-10">
                  <div class="form-group mb-3">
                    <BaseInput
                      type="text"
                      class="form-control"
                      id="company_name"
                      label="Company Name"
                      required
                      v-model="fields.user.companyName.value"
                      @blur="handleCompanyNameBlur"
                    />
                    <span
                      v-show="fields.user.companyName.error"
                      class="text-danger"
                      >{{ fields.user.companyName.msg }}</span
                    >
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="col-lg-8 mx-auto d-flex justify-content-center mb-5">
            <button
              id="submit"
              class="btn btn-custom"
              @click="submit"
              :disabled="loading.isLoading"
            >
              <span
                v-if="loading.isLoading"
                class="spinner-border spinner-border-sm me-2"
                role="status"
              ></span>
              {{ loading.isLoading ? loading.message : "Create Account" }}
            </button>
          </div>
        </div>
      </div>
    </form>
  </div>
  <footer class="d-flex flex-column w-100 mx-0">
    <div
      class="d-flex flex-column align-items-center w-100 mx-0 px-5 py-2 lowerBanner"
    >
      <span
        >This exclusive offer is made available through a partnership between
        BBB of Southern Nevada and LightSpeed VT.</span
      >
    </div>
    <div class="footer d-flex flex-column w-100 align-items-center p-4">
      <span
        >© 2025 LightSpeed VT |
        <a
          href="https://support.lightspeedvt.com/docs/privacy-notice"
          target="_blank"
          >Privacy Notice</a
        >
        |
        <a
          href="https://support.lightspeedvt.com/docs/disclaimer"
          target="_blank"
          >Disclaimer</a
        >
        |
        <a
          href="https://support.lightspeedvt.com/docs/terms-conditions/"
          target="_blank"
          >Terms of Use</a
        ></span
      >
      <span
        >11411 Southern Highlands Pkwy. Las Vegas, NV | (702) 369-4260 |
        <a href="mailto:support@lightspeedvt.com" target="_blank"
          >support@lightspeedvt.com</a
        ></span
      >
    </div>
  </footer>
</template>

<style scoped>
body {
  text-wrap: balance;
}
.btn-custom {
  background-color: #f76c5e;
  border-color: #f76c5e;
  color: #ffffff;
  font-weight: 700;
  font-size: 18px;
  line-height: 22.32px;
  padding: 16px 12px;
  border-radius: 12px;
}
.btn-custom:hover {
  box-shadow: -1px 5px 10px -5px rgba(0, 0, 0, 0.5);
}
.topBanner {
  background-color: #1f3952;
  border-bottom: 1px solid #272c30;
  color: #ffffff;
  font-size: 16px;
  line-height: 24px;
  font-weight: 700;
  padding: 10px 0;
  z-index: 1000;
}
.logoLSVT {
  width: 100%;
  max-width: 253px;
  height: auto;
  object-fit: contain;
}
.logoBBB {
  width: auto;
  height: 45px;
  object-fit: contain;
}
.lowerBanner {
  background-color: #1f3952;
  border-bottom: 1px solid #272c30;
  color: #ffffff;
  font-size: 12px;
  line-height: 18px;
  font-weight: 400;
}
footer {
  background-color: #f7fafd;
}
.footer {
  color: #212121;
  font-size: 14px;
  font-weight: 400;
  line-height: 25.2px;
}
.footer a {
  color: #2098d0;
  text-decoration: none;
}
footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 100;
}

.m-4 {
  padding-bottom: 150px; 
}
@media screen and (min-width: 764px) {
  .topBanner {
    font-size: 18px;
    line-height: 27px;
  }
  .logoLSVT {
    max-width: 423px;
  }
}
@media screen and (min-width: 1024px) {
  .topBanner {
    font-size: 20px;
    line-height: 30px;
  }
}
</style>
