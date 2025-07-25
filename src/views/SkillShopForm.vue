
<script setup>
import { ref, reactive, onMounted } from 'vue';
import axios from 'axios';
import BaseInput from '@/components/BaseInput.vue';

const sysId = ref('')
const apiKey = ref('')
const encodedKey = ref('')
let courseList =  reactive([])
let pagination = reactive({
    pageCount: '',
    currentPage: 1
})

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

const getCourseCount = async (apiEncodedKey) => {
    const options = {
        method: 'GET',
        url: 'https://webservices.lightspeedvt.net/REST/V1/courses/count',
        headers: {Accept: 'application/json', Authorization: 'Basic ' + apiEncodedKey}
        };

        try {
        const { data } = await axios.request(options);
        return data
        } catch (error) {
        console.error(error);
        }
}

const getCourses = async (apiEncodedKey) => {

    
    for(let i = 1; i <= pagination.pageCount; i ++){
        const options = {
            method: 'GET',
            url: 'https://webservices.lightspeedvt.net/REST/V1/courses',
            params: {itemsPerPage: '200', page: i},
            headers: {Accept: 'application/json', 'Content-Type': 'application/json', Authorization: `Basic ${apiEncodedKey}`}
        };

        try {
            // setTimeout( () => {
            //     console.log(`sleeping: ${i}| page count: ${pageCount}`)
            // },1000)
            
            const { data } = await axios.request(options);
            console.log(data)
        // for(let i=0; i<data.length; i++){
            
        // }
            courseList.push(data)
        } catch (error) {
            console.error(error);
        }

    }
}

const submitAPIKey = async () => {
    const data = await getCourses(encodedKey.value)
    // courseList.push(await getCourses())
    console.log(courseList)
}

onMounted( async () => {
    encodedKey.value = btoa(`${apiKey.value}:lsvt`)
    const courseCount = await getCourseCount(encodedKey.value)
    pagination.pageCount = Math.ceil((courseCount + 199) / 200)

    console.log(pagination)
})
</script>

<template>
    <div class="mb-5">
        <div class="d-flex flex-column">
            <BaseInput label="System Id" type="Number" v-model="sysId"/>
            <BaseInput label="API Key" type="text" v-model="apiKey"/>
        </div>
        <div>
            <button @click="submitAPIKey">
                Continue
            </button>
        </div>
    </div>

    <div v-show="courseList.length > 0" class="mt-5 overflow-auto" style="height: 30rem; border-width: var(--bs-border-width) 0;">
        <table class="table table-bordered">
            <thead>
                <tr>
                    <th scope="col" class="position-sticky top-0 border border-secondary-subtle">Course ID</th>
                    <th scope="col" class="position-sticky top-0 border border-secondary-subtle">Course Name</th>
                    <th scope="col" class="position-sticky top-0 border border-secondary-subtle">Category ID</th>
                    <th scope="col" class="position-sticky top-0 border border-secondary-subtle">Category Name</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="course in courseList[pagination.currentPage]">
                        <th scope="row">{{ course.courseId }}</th>
                        <td>{{ course.courseName }}</td>
                        <td>{{ course.categoryId }}</td>
                        <td>{{ course.categoryName }}</td>
                </tr>
            </tbody>
        </table>
        <div>
            <nav aria-label="Page navigation example">
                <ul class="pagination">
                    <!-- <li class="page-item">
                    <a class="page-link" href="#" aria-label="Previous">
                        <span aria-hidden="true">&laquo;</span>
                    </a>
                    </li> -->


                    <li v-for="(page, index) in pagination.pageCount" class="page-item">
                        <a class="page-link" href="#">{{ page }}</a>
                    </li>



                    <!-- <li class="page-item">
                    <a class="page-link" href="#" aria-label="Next">
                        <span aria-hidden="true">&raquo;</span>
                    </a>
                    </li> -->
                </ul>
            </nav>
        </div>
    </div>
</template>

