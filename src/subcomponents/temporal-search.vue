<i18n>
    {
        "fr": {
            "from": "Du",
            "inconsistent_date":"La date finale doit être strictement supérieure à la date initiale!",
            "to": "Au"
        }, 
        "en": {
            "from": "From",
            "inconsistent_date": "The final date must be strictly greater than the initial date!",
            "to": "To"
        }
    }
</i18n>
<template>
 <div class="temporal-container">
    <div>
        <label :style="{color:color}">{{$t('from')}} </label>
        <span class="datepicker-container" :class="{error: error}"  >
            <Datepicker v-model="frome" :locale="locale" :lower-limit="lowerLimit" :upper-limit="upperLimit"
            :disable-time="true" :format="format" 
            :clearable="true" :typeable="true" @input="startChange"/> ({{ format.toLowerCase()}})
        </span>
    </div>
    <div>
        <label :style="{color:color}">{{$t('to')}} </label>
        <span class="datepicker-container" :class="{error: error}">
            <Datepicker v-model="to" :locale="locale" :lower-limit="lowerLimit" :upper-limit="upperLimit"
            :disable-time="true" :format="format"
            :clearable="true" :typeable="true"  @input="endChange"/> ({{ format.toLocaleLowerCase()}})
        </span>
    </div>
    <div v-if="error" class="error">{{ $t('inconsistent_date')}}</div>
  </div>

</template>
<script>
import 'vue2-datepicker/index.css'
  import Datepicker from 'vue2-datepicker'
  import { fr } from 'date-fns/locale'
  export default {
    name: 'TemporalSearch',
    components: {
        Datepicker
    },
    props: {
      value: {
        type: Object,
        default: () => {return {start:null, end: null}}
      },
      lang: {
          type: String,
          default: 'en'
      },
      color: {
          type: String,
          default: '#ffff00'
      },
      format: {
          type: String,
          default: 'MM/DD/YYYY'
      },
      dayMin: {
          type: String,
          default: null
      },
      dayMax: {
          type: String,
          default: null
      }
    },
    data () {
        return {
            frome: null,
            to: null,
            start: null,
            end: null,
            error: null
        }
    },
    computed: {
        upperLimit () {
            if (this.dayMax) {
                return new Date(this.dayMax)
            }
            return new Date()
        },
        lowerLimit () {
            if (this.dayMin) {
                return new Date(this.dayMin)
            }
            return null
        },
        locale () {
            if (this.lang === 'fr') {
                return fr
            }
            return null
        }
    },
    mounted () {
        this.$i18n.locale = this.lang
        if (this.value.start) {
            this.frome = new Date(this.value.start)
        }
        if (this.value.end) {
            this.to = new Date(this.value.end)
        }
    },
    methods: {
        startChange(input) {
            this.value.start = this.dateToString(input)
         
            this.dateChange('start')
        },
        endChange(input) {
            this.value.end = this.dateToString(input)
            this.dateChange('end')
        },
        dateChange(key) {
            if (this.value.start && this.value.end && this.value.start >= this.value.end) {
                this.error = true
                return 
            }
            this.error = false
            this.$emit('input', this.value)
        },
        dateToString ( date) {
            if (!date) {
                return null
            }
            const offset = date.getTimezoneOffset()
            date = new Date(date.getTime() - (offset*60*1000)); 
            return date.toISOString().split('T')[0]
        
        }
    }
}
</script>
<style>
.mx-datepicker-main {
    background: white;
} 
.v3dp__datepicker input[type="text"] {
    border: none;
  background-color: transparent;
  padding: 5px 10px;
  outline: none;
}
</style>
<style scoped>
.formater-search-box .box .temporal-container {
    color: var(--vt-c-text-light-1);
}
label {
    display:inline-block;
    width:45px;
    padding:2px 0 2px 3px;
    margin-right:2px;
}

label:first-letter {
    text-transform:uppercase;
}
.temporal-container {
    margin-left:10px;
   
}
.temporal-container > div{
    margin-top:5px;
}
span.datepicker-container {
    display:inline-block;
     min-width:270px;
}

span.datepicker-container.error {
    border: 1px solid darkred;
}
.error {
    color: darkred;
    text-align: left;
    }
</style>