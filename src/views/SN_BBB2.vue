<script setup>
import { reactive, onMounted } from 'vue';
import axios from 'axios';
import BaseInput from '@/components/BaseInput.vue';
import { states } from '../../utils/lists.js';
import SelectInput from '@/components/forms/SelectInput.vue';

const api_key = import.meta.env.VITE_API_KEY;
const api_secret = import.meta.env.VITE_API_SECRET;

const fields = reactive({
    company: {
        name: { value: '', error: false, msg: 'required' },
        address: { value: '', error: false, msg: 'required' },
        city: { value: '', error: false, msg: 'required' },
        state: { value: '', error: false, msg: 'required' },
        zip: { value: '', error: false, msg: 'required' },
    },
    user: {
        firstName: { value: '', error: false, msg: 'required' },
        lastName: { value: '', error: false, msg: 'required' },
        email: { value: '', error: false, msg: 'required' },
        phone: { value: '', error: false, msg: 'required' },
    }
});

const thankyouModal = reactive({ show: false });
let errorCount = 0;

function validEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
}

let onloadCallback = function () {
    grecaptcha.render('g-recaptcha', {
        'sitekey': '6LceljgrAAAAADZINbL-yMtGZDHm58D-sCnmx-74'
    });
};

onMounted(() => {
  window.onloadCallback = onloadCallback;  // expose globally
  const recaptchaScript = document.createElement('script');
  recaptchaScript.src = 'https://www.google.com/recaptcha/api.js?onload=onloadCallback&render=explicit';
  recaptchaScript.async = true;
  recaptchaScript.defer = true;
  document.head.appendChild(recaptchaScript);
});


const submit = () => {
    const formData = new FormData();
    errorCount = 0;
    let capRes = grecaptcha.getResponse() || '';

    if (capRes.length == 0) {
        document.querySelector('#g-recaptcha').setAttribute('class', 'border border-danger');
        return;
    } else {
        document.querySelector('#g-recaptcha').classList.remove('border', 'border-danger');
    }

    for (let field in fields) {
        for (let subField in fields[field]) {
            if (fields[field][subField].value == "") {
                fields[field][subField].error = true;
                errorCount += 1;
            } else if (subField == 'email' && !validEmail(fields[field][subField].value)) {
                fields[field][subField].error = true;
                fields[field][subField].msg = "Please enter a valid email address";
                errorCount += 1;
            } else {
                fields[field][subField].error = false;
                formData.append(`${field} ${subField}`, fields[field][subField].value);
            }
        }
    }

    if (errorCount == 0) {
        axios.post('https://hooks.zapier.com/hooks/catch/3298865/27t9ue6/', formData)
            .then(function (res) {
                if (res.status == 200) {
                    thankyouModal.show = true;
                }
            });
    }
};
</script>
<style scoped>
.card-header:first-child {
    background-color: #00afd7;
    color: #fff;
}
</style>

<template>
  <div class="m-4">
    <form @submit.prevent v-show="!thankyouModal.show">
      <div class="container mx-auto d-flex flex-column">
        <div class="my-5 text-center">
          <h4 class="col-lg-10 mx-auto fs-2 text-capitalize">Southern Nevada Better Business Bureau Registration</h4>
          <div class="col-6 mx-auto">
            <span>
              This form will generate a new account. You will receive an email with your account credentials.
            </span>
            <br>
            <span>
              Have questions? <a href="https://support.lightspeedvt.com/docs/contact" target="_blank">CLICK HERE</a> to contact the LightSpeed VT Client Care Team.
            </span>
            <br><hr>
          </div>
        </div>

        <div class="row d-flex flex-column">

          <div class="mb-3">
            <div class="col-12 col-lg-8 mx-auto card rounded position-relative mb-5 shadow-sm">
              <div class="card-header fw-bold">User Information</div>
              <div class="card-body p-4">
                <div class="row justify-content-center">
                  <div class="col col-lg-5">
                    <div class="form-group mb-3">
                      <BaseInput type="text" class="form-control" id="first_name" label="First Name" required v-model="fields.user.firstName.value" />
                      <span v-show="fields.user.firstName.error" class="text-danger">{{ fields.user.firstName.msg }}</span>
                    </div>
                  </div>
                  <div class="col col-lg-5">
                    <div class="form-group mb-3">
                      <BaseInput type="text" class="form-control" id="last_name" label="Last Name" required v-model="fields.user.lastName.value" />
                      <span v-show="fields.user.lastName.error" class="text-danger">{{ fields.user.lastName.msg }}</span>
                    </div>
                  </div>
                </div>
                <div class="row justify-content-center">
                  <div class="col-lg-5">
                    <div class="form-group mb-3">
                      <BaseInput type="email" class="form-control" id="user_email" label="Email" required v-model="fields.user.email.value" />
                      <span v-show="fields.user.email.error" class="text-danger">{{ fields.user.email.msg }}</span>
                    </div>
                  </div>
                  <div class="col-lg-5">
                    <div class="form-group mb-3">
                      <BaseInput type="phone" class="form-control" id="user_phone" label="Phone Number" required v-model="fields.user.phone.value" />
                      <span v-show="fields.user.phone.error" class="text-danger">{{ fields.user.phone.msg }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="mb-3">
            <div class="col-12 col-lg-8 mx-auto card rounded position-relative mb-5 shadow-sm">
              <div class="card-header fw-bold">Company Information</div>
              <div class="card-body p-4">
                <div class="col-lg-10 mx-auto">
                  <div class="form-group mb-3">
                    <BaseInput type="text" class="form-control" id="companyName" label="Name" required v-model="fields.company.name.value" />
                    <span v-show="fields.company.name.error" class="text-danger">{{ fields.company.name.msg }}</span>
                  </div>
                </div>
                <div class="col-lg-10 mx-auto">
                  <div class="form-group mb-3">
                    <BaseInput type="text" class="form-control" id="company_address" label="Address" required v-model="fields.company.address.value" />
                    <span v-show="fields.company.address.error" class="text-danger">{{ fields.company.address.msg }}</span>
                  </div>
                </div>
                <div class="col-lg-10 mx-auto">
                  <div class="form-group mb-3">
                    <BaseInput type="text" class="form-control" id="company_city" label="City" required v-model="fields.company.city.value" />
                    <span v-show="fields.company.city.error" class="text-danger">{{ fields.company.city.msg }}</span>
                  </div>
                </div>
                <div class="row justify-content-center">
                  <div class="col-lg-5">
                    <div class="form-group mb-5">
                      <SelectInput :list="states" class="form-control" id="company_state" label="State" required v-model="fields.company.state.value" />
                      <span v-show="fields.company.state.error" class="text-danger">{{ fields.company.state.msg }}</span>
                    </div>
                  </div>
                  <div class="col-lg-5">
                    <div class="form-group mb-4">
                      <BaseInput type="text" class="form-control" id="company_zip" label="Zip" required v-model="fields.company.zip.value" />
                      <span v-show="fields.company.zip.error" class="text-danger">{{ fields.company.zip.msg }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="col-lg-8 mx-auto d-flex mb-5">
            <div id="g-recaptcha"></div>
          </div>
          <div class="col-lg-8 mx-auto d-flex mb-5">
            <button id="submit" class="btn btn-primary" @click="submit">Submit</button>
          </div>
        </div>
      </div>
    </form>

    <div v-show="thankyouModal.show">
      <div class="col-12 col-lg-6 mx-auto card p-4 rounded position-relative mb-5 shadow-sm">
        <div class="col-lg-10 mx-auto">
          <div class="form-group mb-3">
            <span>Thank you for signing up! Here is a link where you can sign into your new account. <a href="https://snbbb.lightspeedvt.com/" target="_blank">https://snbbb.lightspeedvt.com/</a></span>
            <br><br>
            <span>Your username and password is the email address that you entered. You'll also receive an email with your account credentials shortly.</span>
            <br><br><hr>
            <span>
              Have questions? <a href="https://support.lightspeedvt.com/docs/contact" target="_blank">CLICK HERE</a> to contact the LightSpeed VT Client Care Team.
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
  </template>