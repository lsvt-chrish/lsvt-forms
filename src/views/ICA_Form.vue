<script setup>
import { reactive } from 'vue';
import axios from 'axios';
import BaseInput from '@/components/BaseInput.vue';

let errorCount = 0
const fields = reactive({
    name: {value: '', error: false},
    email: {value: '', error: false}
})

const thankyouModal = reactive({show: false})

const submit = (e) => {

    for( let field in fields){
        errorCount = 0
        if(fields[field].value == ""){
            fields[field].error = true
            errorCount += 1

        }else{
            fields[field].error = false
        }

    }

    if(errorCount == 0){
        const formData = new FormData
        for( let field in fields){
            formData.append(field, fields[field].value)
        }

        const entries = [...formData.entries()]
        console.log(entries)

        axios.post('https://hooks.zapier.com/hooks/catch/3298865/2w8msrp/', formData)
        .then(function(res){
            console.log(res)
            if(res.status == 200){
                thankyouModal.show = true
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
                    <h4 class="col-lg-10 mx-auto fs-2 capitalize">
                        <span>This form will generate the:</span><br>
                        <span><strong>Independent Contractor Agreement For Licensing Specialists</strong></span><br>
                        <span>and send it for digital signature to the rep.</span>
                    </h4>
                    <!-- <div class="col-6 mx-auto">
                        <span>
                            This form will generate the correct "Consulting Agreement” and send it for digital signature to your customer. Please enter in the agreement information below.
                        </span>
                        <br>
                        <span>
                            Have questions? <a href="https://support.lightspeedvt.com/docs/contact" target="_blank">CLICK HERE</a> to contact the LightSpeed VT Client Care Team.
                        </span>
                    </div> -->
                </div>
                <div class="row d-flex flex-column">
                    
                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded mb-3 position-relative shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Client Information</span></strong>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="text" class="form-control" id="name" label="Name" required v-model="fields.name.value"/>
                                    <span v-show="fields.name.error" class="text-danger">Required</span>
                                </div>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="email" class="form-control" id="email" label="Email" required v-model="fields.email.value"/>
                                    <span v-show="fields.email.error" class="text-danger">Required</span>
                                </div>
                            </div>
                        </div>
                        <div class="col-lg-8 mx-auto mb-5">
                            <small>NOTE - a copy of this agreement will go to the email address of the Representative noted above, and also to: accounting@lightspeedvt.com</small>
                        </div>
                    </div>
                    <div class="col-lg-8 mx-auto d-flex mb-5">
                        <button id="submit" class="btn btn-primary" @click="submit">
                            Submit Agreement for Signing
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
                        <span>The Independent Contractor Agreement For Licensing Specialists form has been sent!</span>
                        <br>
                        <span></span>
                        <br><br>
                        <span>
                            <a onclick="location.reload();"><strong>Click Here</strong></a> to send another agreement.
                        </span>
                    </div>
                </div>
            </div>
    
        </div>
    </div>
</template>
