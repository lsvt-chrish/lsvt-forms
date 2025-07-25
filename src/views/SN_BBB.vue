<script setup>
import { reactive, onMounted } from 'vue';
import axios from 'axios';
import BaseInput from '@/components/BaseInput.vue';
import { states } from '../../utils/lists.js'
import SelectInput from '@/components/forms/SelectInput.vue';

const api_key = import.meta.env.VITE_SN_BBB_API_KEY
const api_secret = import.meta.env.VITE_SN_BBB_API_SECRET

const fields = reactive({
    company : {
        name : {value: '', error: false, msg: 'required'},
        address : {value: '', error: false, msg: 'required'},
        city : {value: '', error: false, msg: 'required'},
        state : {value: '', error: false, msg: 'required'},
        zip : {value: '', error: false, msg: 'required'},

    },
    user : {
        firstName : {value: '', error: false, msg: 'required'},
        lastName : {value: '', error: false, msg: 'required'},
        email : {value: '', error: false, msg: 'required'},
        phone : {value: '', error: false, msg: 'required'},
    }    
})

const thankyouModal = reactive({show: false})
let errorCount = 0
let usernameAvailable = false

let checkUsernameAvailability = (username) => {
    console.log('Checking username availability for:', username)
    
    return axios.get('https://webservices.lightspeedvt.net/REST/V1/users/userNameAvailability', {
        params: {username: username},
        headers: {
            Accept: 'application/json',
            Authorization: `Basic ${btoa(`${api_key}:${api_secret}`)}`
        }
    })
    .then(function(res){
        console.log('Username availability response:', res.data)
        return res.data
    })
    .catch(function(error) {
        console.error('Error checking username availability:', error)
        return true // Assume available if there's an error
    })
}

const handleEmailBlur = async () => {
    const email = fields.user.email.value.trim()
    
    // Check if email is blank
    if (!email || email === '') {
        fields.user.email.error = true
        fields.user.email.msg = 'Email is required'
        return
    }
    
    // Check if email format is valid
    if (!validEmail(email)) {
        fields.user.email.error = true
        fields.user.email.msg = 'Please enter a valid email address'
        return
    }
    
    // Check username availability
    try {
        usernameAvailable = await checkUsernameAvailability(email)
        
        if (!usernameAvailable) {
            fields.user.email.error = true
            fields.user.email.msg = 'This email is already taken as a username'
        } else {
            fields.user.email.error = false
            fields.user.email.msg = 'required'
        }
    } catch (error) {
        console.error('Error checking username availability:', error)
        fields.user.email.error = true
        fields.user.email.msg = 'Error checking username availability'
    }
}

function validEmail(email) {
  // Simple regex pattern for email validation
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

let recaptchaWidgetId = null

let onloadCallback = function() {
    // Clear any existing captcha
    if (recaptchaWidgetId !== null) {
        grecaptcha.reset(recaptchaWidgetId)
    }
    
    // Render new captcha
    recaptchaWidgetId = grecaptcha.render('g-recaptcha', {
        'sitekey' : '6LceljgrAAAAADZINbL-yMtGZDHm58D-sCnmx-74',
        'callback': function() {
            // Optional: Handle successful captcha completion
            console.log('Captcha completed successfully')
        },
        'expired-callback': function() {
            // Handle expired captcha
            console.log('Captcha expired')
        }
    });
};

const loadRecaptcha = () => {
    // Check if script already exists
    let existingScript = document.querySelector('script[src*="recaptcha/api.js"]')
    
    if (existingScript) {
        // Script exists, just render captcha
        onloadCallback()
    } else {
        // Script doesn't exist, create and load it
        let recaptchaScript = document.createElement('script')
        recaptchaScript.setAttribute('src', 'https://www.google.com/recaptcha/api.js?render=explicit')
        recaptchaScript.setAttribute('defer', 'defer')
        recaptchaScript.setAttribute('async', 'async')
        
        // Add onload handler to ensure captcha renders after script loads
        recaptchaScript.onload = function() {
            // Wait a bit to ensure grecaptcha is fully loaded
            setTimeout(() => {
                onloadCallback()
            }, 100)
        }
        
        document.head.appendChild(recaptchaScript)
    }
}

onMounted(() => {
    loadRecaptcha()
})

const reloadCaptcha = () => {
    if (typeof grecaptcha !== 'undefined' && recaptchaWidgetId !== null) {
        grecaptcha.reset(recaptchaWidgetId)
    } else {
        // If grecaptcha is not available, reload the entire script
        loadRecaptcha()
    }
}

const submit = () => {
    const formData = new FormData
    errorCount = 0
    
    // Check if grecaptcha is available
    if (typeof grecaptcha === 'undefined') {
        console.error('reCAPTCHA not loaded')
        loadRecaptcha()
        return
    }
    
    let capRes = grecaptcha.getResponse() || ''
    if(capRes.length == 0){
        document.querySelector('#g-recaptcha').setAttribute('class', 'border border-danger')
        return
    }else{
        document.querySelector('#g-recaptcha').removeAttribute('class', 'border border-danger')
    }
    if(capRes.length > 0){
        //validate inputs
        for( let field in fields){ //company and user objects
            for( let subField in fields[field]){
                if(fields[field][subField].value == ""){
                    fields[field][subField].error = true
                    errorCount += 1
                }else if(subField == 'email' && !validEmail(fields[field][subField].value)){
                    fields[field][subField].error = true
                    fields[field][subField].msg = "Please enter a valid email address"
                    errorCount += 1
                }else if(subField == 'email' && !usernameAvailable){
                    fields[field][subField].error = true
                    fields[field][subField].msg = "This email is already taken as a username"
                    errorCount += 1
                }
                else{
                    fields[field][subField].error = false
                    formData.append(`${field} ${subField}`, fields[field][subField].value)
                }
            }
        }
    }

    //submit form if inputs are valid
    if(errorCount == 0){
        const entries = [...formData.entries()]
        console.log(entries)
        axios.post('https://hooks.zapier.com/hooks/catch/3298865/27t9ue6/', formData)
        .then(function(res){
            if(res.status == 200){
                window.location.href = 'https://lightspeedvt.com/bbb-ty/'
            }
        })
    }
}

</script>

<template>
    <div class="m-4">
        <form @submit.prevent v-show="!thankyouModal.show">
            <div class="container mx-auto d-flex flex-column">
                <div class="my-5 text-center">
                    <h4 class="col-lg-10 mx-auto fs-2 capitalize">Southern Nevada Better Business Bureau</h4>
                    <div class="col-6 mx-auto">
                        <span>
                            This form will generate a new account. You will receive an email with your account credentials.
                        </span>
                        <br>
                        <span>
                            Have questions? <a href="https://support.lightspeedvt.com/docs/contact" target="_blank">CLICK HERE</a> to contact the LightSpeed VT Client Care Team.
                        </span>
                        <br><hr>
                        <!-- <span>
                            <a href="https://go.screenpal.com/watch/cThj03nQksw" target="_blank">CLICK HERE</a> for a quick explainer video on how to use this form.
                        </span> -->
                    </div>
                </div>
                <div class="row d-flex flex-column">
                    
                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">User Information</span></strong>
                            </div>
                            <div class="row justify-content-center">
                                <div class="col col-lg-5">
                                    <div class="form-group mb-3">
                                        <BaseInput type="text" class="form-control" id="first_name" label="First Name" required v-model="fields.user.firstName.value"/>
                                        <span v-show="fields.user.firstName.error" class="text-danger">{{ fields.user.firstName.msg }}</span>
                                    </div>
                                </div>
                                <div class="col col-lg-5">
                                    <div class="form-group mb-3">
                                        <BaseInput type="text" class="form-control" id="last_name" label="Last Name" required v-model="fields.user.lastName.value"/>
                                        <span v-show="fields.user.lastName.error" class="text-danger">{{ fields.user.lastName.msg }}</span>
                                    </div>
                                </div>
                            </div>
                            <div class="row justify-content-center">
                                <div class="col-lg-5">
                                    <div class="form-group mb-3">
                                        <BaseInput type="email" class="form-control" id="user_email" label="Email (This will be your username)" required v-model="fields.user.email.value" @blur="handleEmailBlur"/>
                                        <span v-show="fields.user.email.error" class="text-danger">{{ fields.user.email.msg }}</span>
                                    </div>
                                </div>
                            <div class="col-lg-5">
                                <div class="form-group mb-3">
                                    <BaseInput type="phone" class="form-control" id="user_phone" label="Phone Number" required v-model="fields.user.phone.value"/>
                                    <span v-show="fields.user.phone.error" class="text-danger">{{ fields.user.phone.msg }}</span>
                                </div>
                            </div>
                            </div>
                        </div>
                    </div>

                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Company Information</span></strong>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="text" class="form-control" id="companyName" label="Name" required v-model="fields.company.name.value"/>
                                    <span v-show="fields.company.name.error" class="text-danger">{{ fields.company.name.msg }}</span>
                                </div>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="text" class="form-control" id="company_address" label="Address" required v-model="fields.company.address.value"/>
                                    <span v-show="fields.company.address.error" class="text-danger">{{ fields.company.address.msg }}</span>
                                </div>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="text" class="form-control" id="company_city" label="City" required v-model="fields.company.city.value"/>
                                    <span v-show="fields.company.city.error" class="text-danger">{{ fields.company.city.msg }}</span>
                                </div>
                            </div>
                            <div class="row justify-content-center">
                                <div class="col-lg-5">
                                    <div class="form-group mb-5">
                                        <SelectInput :list="states" class="form-control" id="company_state" label="State" required v-model="fields.company.state.value"/>
                                        <span v-show="fields.company.state.error" class="text-danger">{{ fields.company.state.msg }}</span>
                                    </div>
                                </div>
                                <div class="col-lg-5">
                                    <div class="form-group mb-4">
                                        <BaseInput type="text" class="form-control" id="company_zip" label="Zip" required v-model="fields.company.zip.value"/>
                                        <span v-show="fields.company.zip.error" class="text-danger">{{ fields.company.zip.msg }}</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="col-lg-8 mx-auto d-flex flex-column align-items-center mb-5">
                        <div id="g-recaptcha"></div>
                        <div class="mt-2">
                            <small class="text-muted">If the captcha doesn't load, <button type="button" class="btn btn-link btn-sm p-0" @click="reloadCaptcha">click here to reload</button></small>
                        </div>
                    </div>
                    <div class="col-lg-8 mx-auto d-flex mb-5">
                        <button id="submit" class="btn btn-primary" @click="submit">
                            Submit
                        </button>
                    </div>
                </div>
            </div>
        </form>
    
        <div v-show="thankyouModal.show">
            <div class="col-12 col-lg-6 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                <div class="d-flex">
                    <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Success!</span></strong>
                </div>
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