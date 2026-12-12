<template>
    <div class="fixed -top-2.5 -left-8 lg:left-auto lg:right-39 lg:top-5 duration-300 z-50">


           <div @click="toggleThemeButton" class="rounded-full border-3 border-primary/30 shadow-md shadow-primary/40 cursor-pointer overflow-hidden flex justify-between items-center relative w-50 lg:scale-75 scale-60 lg:hover:scale-90 duration-300 h-20 bg-[#292828]">
    
    
                <div :class="toggleThemeButtonStatus === false ? 'w-2/3' : 'w-full'" class="absolute w-1/2 h-full rounded-full z-50 border-black/15 duration-200 bg-linear-to-b from-[#3e3e3e] from-20% to-[#151515] overflow-hidden">
    
                    <div class="w-12 h-12 border-2 bg-[#3e3e3e] absolute right-4 rounded-full top-4 border-white/10"
                    
            
                    </div>


                </div>
                <div class="w-1/2 bg-primary h-[75%] mr-3 right-0 absolute rounded-r-full">
                        <div class="w-20 h-21 -top-3 right-11 bg-[#292828] rounded-full absolute bottom-10">
         
                        </div>
                </div>

                </div>

            

       </div>



    
</template>

<script setup>



const toggleThemeButtonStatus = ref(false)



function toggleThemeButton () {
    
    toggleThemeButtonStatus.value = !toggleThemeButtonStatus.value
    toggleBack()
    changeTheme()
}

function toggleBack (){
    setTimeout(() => {
        toggleThemeButtonStatus.value = false
    }, 400);
}




const themeIndex = ref(0)

const selectedColor = ref('red')

onMounted(() => {
    const savedColor = localStorage.getItem('themeColor') || '#22C55E'

    selectedColor.value = savedColor

    document.documentElement.style.setProperty(
        '--app-primary',
        savedColor
    )
})

const changeTheme = (color) => {
    themeIndex.value++

    if(themeIndex.value > colors.value.length - 1){

        themeIndex.value = 0
    }

    console.log(themeIndex.value);
    selectedColor.value = colors.value[themeIndex.value].color
    console.log(colors.value[themeIndex.value].name)
    console.log(selectedColor.value);
    

    document.documentElement.style.setProperty(
        '--app-primary',
        selectedColor.value
    )
}

const colors = ref([
    { name: 'Green', color: '#22C55E' },
    { name: 'Amber', color: '#FFB400' },
    { name: 'Blue', color: '#5394fc' },
])

watch(
    selectedColor,(newValue, oldValue)=>{

        localStorage.setItem('themeColor',newValue)
        
    }
)

</script>
