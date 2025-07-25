<script setup>
import { reactive } from 'vue';
import axios from 'axios';
import BaseInput from '@/components/BaseInput.vue';
import BaseRadio from '@/components/BaseRadio.vue';

const fields = reactive({
    companyName : {value: '', error: false},
    clientFullName : {value: '', error: false},
    clientEmail : {value: '', error: false},
    licenseType : {value: 'monetize', error: false},
    consultingTier : {value: '', error: false},
    terms : {value: 'Upon receipt of this signed Agreement, an invoice will be emailed and payment will be due upon receipt.', error: false},
    repEmail: {value: '', error: false},
    notATestCheckBox: {value: true, error: false}
})

const consultType = reactive({
    monetize : {
        premier: {
            name: "premier", 
            price: "20,000", 
            description: "Consulting services for Client; Company does not charge its consulting clients for various services that may be needed; however, this does not include any production services."
        },
        premium: {
            name: "premium", 
            price: "30,000", 
            description: "Consulting services for Client; Company does not charge its consulting clients for various services that may be needed; however, we must limit production services to (2) two hours of interactive content."
        },
        pro: {
            name: "pro", 
            price: "60,000", 
            description: "Consulting services for Client; Company does not charge its consulting clients for various services that may be needed; however, we must limit production services to (5) five hours of interactive content."
        },
        platinum: {
            name: "platinum", 
            price: "90,000", 
            description: "Consulting services for Client; Company does not charge its consulting clients for various services that may be needed; however, we must limit production services to (10) ten hours of interactive content. In addition, Platinum Tier Clients will be interviewed on Brad Lea's podcast, Dropping Bombs."
        },
    },
    train : {
        premium: {
            name: "premium", 
            price: "10,000", 
            description: "Consulting services for Client; Company does not charge its consulting clients for various services that may be needed."
        },
        pro: {
            name: "pro", 
            price: "20,000", 
            description: "Consulting services for Client; Company does not charge its consulting clients for various services that may be needed; however, we must limit production services to (1) one hour of interactive content."
        },
        platinum: {
            name: "platinum", 
            price: "30,000", 
            description: "Consulting services for Client; Company does not charge its consulting clients for various services that may be needed; however, we must limit production services to (2) two hours of interactive content."
        }
    }
})

let errorCount = 0
const thankyouModal = reactive({show: false})

const clearTier = () => {
    fields.consultingTier.value = ""
    
    if(document.querySelector("input[name='consulting-tier']:checked")){
        document.querySelector("input[name='consulting-tier']:checked").checked = false
    }
}

const submit = (e) => {

    for( let field in fields){
        if(fields[field].value == ""){
            if(field != 'notATestCheckBox'){
                fields[field].error = true
                errorCount += 1
            }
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

        axios.post('https://hooks.zapier.com/hooks/catch/3298865/2kwxqlf/', formData)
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
                    <h4 class="col-lg-10 mx-auto fs-2 capitalize">Digital Signing Tool For Consulting Agreements</h4>
                    <div class="col-6 mx-auto">
                        <span>
                            This form will generate the correct "Consulting Agreement” and send it for digital signature to your customer. Please enter in the agreement information below.
                        </span>
                        <br>
                        <span>
                            Have questions? <a href="https://support.lightspeedvt.com/docs/contact" target="_blank">CLICK HERE</a> to contact the LightSpeed VT Client Care Team.
                        </span>
                        <br><hr>
                        <span>
                            <a href="https://go.screenpal.com/watch/cThj03nQksw" target="_blank">CLICK HERE</a> for a quick explainer video on how to use this form.
                        </span>
                    </div>
                </div>
                <div class="row d-flex flex-column">
                    
                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Client Information</span></strong>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="text" class="form-control" id="companyName" label="Company Name" placeholder="If this is a person and not a company, please just put their first and last name here" required v-model="fields.companyName.value"/>
                                    <span v-show="fields.companyName.error" class="text-danger">Required</span>
                                </div>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="text" class="form-control" id="clientFullName" label="Client's First and Last Name" required v-model="fields.clientFullName.value"/>
                                    <span v-show="fields.clientFullName.error" class="text-danger">Required</span>
                                </div>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3">
                                    <BaseInput type="email" class="form-control" id="clientEmail" label="Client's Email" required v-model="fields.clientEmail.value"/>
                                    <span v-show="fields.clientEmail.error" class="text-danger">Required</span>
                                </div>
                            </div>
                        </div>
                    </div>
        
        
                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">License Type</span></strong>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <div class="form-group mb-3 mx-auto">
                                    <span>
                                        Select which License type the client will use, and this selection will generate the correct agreement template.
                                    </span>
                                    <br>
                                    <div class="d-flex justify-content-around text-start my-3">
                                        <div>
                                            <BaseRadio
                                                v-model="fields.licenseType.value"
                                                type="radio"
                                                label="Monetize"
                                                for="Monetize"
                                                id="monetize-agreement"
                                                name="licenseType"
                                                value="monetize"
                                                checked="checked"
                                                @change="clearTier"
                                                >Monetize / 20% Rev Share</BaseRadio>
                                        </div>
            
                                        <div>
                                            <BaseRadio
                                                v-model="fields.licenseType.value"
                                                type="radio"
                                                label="Train"
                                                for="Train"
                                                id="train-agreement"
                                                name="licenseType"
                                                value="train"
                                                @change="clearTier"
                                                >Train Your Team</BaseRadio>
                                        </div>
                                    </div>
                                    <span v-show="fields.licenseType.error" class="text-danger">Required</span>
                                </div>
                            </div>
                        </div>
                    </div>
        
                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Consulting Tier</span></strong>
                            </div>
                            <div class="col-lg-10 mx-auto my-3">
                                <div  v-for="(consultPackage, index) in consultType[fields.licenseType.value]" :key="index" >
                                    <BaseRadio
                                    v-model="fields.consultingTier.value"
                                    type="radio"
                                    :id="consultPackage.name"
                                    :value="consultPackage.name"
                                    name="consulting-tier"
                                    >
                                        <strong class="text-capitalize">{{ consultPackage.name}}: (${{ consultPackage.price }}) </strong> {{ consultPackage.description }}
                                    </BaseRadio>
                                    <br>
                                </div>
                                <span v-show="fields.consultingTier.error" class="text-danger">Required</span>
                            </div>
                        </div>
                    </div>
        
                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Terms</span></strong>
                            </div>
                            <div class="col-lg-10 mx-auto my-3">    
                                <!-- <small><em>Please provide custom terms if applicable (optional)</em></small>                         -->
                                <div class="mt-2">
                                    <textarea class="form-control"  id="terms" style="height: 100px" v-model="fields.terms.value"></textarea>
                                </div>
                                <span v-show="fields.terms.error" class="text-danger">Required</span>
                            </div>
                        </div>
                    </div>
    
                    <div class="mb-3">
                        <div class="col-12 col-lg-8 mx-auto border p-4 rounded position-relative mb-5 shadow-sm">
                            <div class="d-flex">
                                <strong class="position-absolute bg-white pe-2 ps-2" style="top: -1.1rem;"><span class="fw-bold">Licensing Specialist Information</span></strong>
                            </div>
                            <div class="col-lg-10 mx-auto">
                                <span>
                                    Licensing Specialist Email - A copy of this signed agreement will be sent to this email address, once signed.
                                </span>
                                <br><br>
                                <div class="form-group mb-3">
                                    <BaseInput type="email" class="form-control" id="salesRepEmail" label="Licensing Specialist Email" v-model="fields.repEmail.value"/>
                                    <span v-show="fields.repEmail.error" class="text-danger">Required</span>
                                </div>
                            </div>
                        </div>
                        <div class="form-check col-8 mx-auto my-4">
                            <label for="notATestCheckBox">When this box is checked, a copy of the signed agreement will also be sent to the Accounting & Billing Departments at LightSpeed VT. ONLY UNCHECK THIS BOX if you are testing this form out, and are sending the agreement to yourself to see what it looks like.</label>
                            <input type="checkbox" class="form-check-input" id="notATestCheckBox" checked v-model="fields.notATestCheckBox.value"/>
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
                        <span>The Consulting Agreement has been sent to your customer!</span>
                        <br>
                        <span>You'll receive an email notification right now that it was sent; and you will receive another email notification once the document is signed.</span>
                        <br><br>
                        <span>
                            <a onclick="location.reload();"><strong>Click Here</strong></a> to send another consulting agreement.
                        </span>
                    </div>
                </div>
            </div>
    
        </div>
    </div>

</template>