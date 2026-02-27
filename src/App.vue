<template>
  <v-app>
    <v-navigation-drawer v-model="isDrawerOpen">
      <v-list>
        <v-list-item title="Menu" prepend-icon="mdi-menu"></v-list-item>
        <v-list-item title="Home" prepend-icon="mdi-home"></v-list-item>
        <v-list-item title="Sobre" prepend-icon="mdi-information"></v-list-item>
        <v-list-item title="Contato" prepend-icon="mdi-email"></v-list-item>
      </v-list>
    </v-navigation-drawer>
    
    <v-app-bar class="border-b">
      <v-app-bar-nav-icon @click="isDrawerOpen = !isDrawerOpen"></v-app-bar-nav-icon>
      <v-app-bar-title>App delivery</v-app-bar-title>

      <template #append>
        <v-btn icon class="mr-2">
          <v-badge dot color="primary">
            <v-icon icon="mdi-bell-outline"></v-icon>
          </v-badge>
        </v-btn>

        <v-avatar class="mr-2">
          <v-img cover src="https://img.freepik.com/fotos-gratis/retrato-de-homem-branco-isolado_53876-40306.jpg?semt=ais_hybrid&w=740&q=80">
          </v-img>
        </v-avatar>
        
      </template>
    </v-app-bar>
    
    <v-main>
      <v-container>
        <v-row>
          <v-col cols="12" md="6" lg="3">
            <v-card>
              <v-img 
                src="https://cdn.vuetifyjs.com/images/cards/sunshine.jpg" 
                height="200px" 
                class="align-end text-white"
                cover>
                <v-card-title>hello</v-card-title>
              </v-img>
              <v-card-title>teste</v-card-title>
              <v-card-text>teste</v-card-text>
              <v-card-actions>
                <v-btn color="primary">Comprar</v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
          <v-col cols="12" md="6" lg="3">
            <v-card>
              <v-img  src="https://blog.biglar.com.br/wp-content/uploads/2024/08/iStock-1398630614.jpg" height="200px" cover></v-img>
              <v-card-title>teste</v-card-title>
              <v-card-text>teste</v-card-text>
              <v-card-actions>
                <v-btn color="primary">Comprar</v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
          <v-col cols="12" md="6" lg="3">
            <v-card>
              <v-img src="https://cdn.vuetifyjs.com/images/cards/sunshine.jpg" height="200px" cover></v-img>
              <v-card-title>teste</v-card-title>
              <v-card-text>teste</v-card-text>
              <v-card-actions>
                <v-btn color="primary">Comprar</v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
          <v-col cols="12" md="6" lg="3">
            <v-card>
              <v-img src="https://cdn.vuetifyjs.com/images/cards/sunshine.jpg" height="200px" cover></v-img>
              <v-card-title>teste</v-card-title>
              <v-card-text>teste</v-card-text>
              <v-card-actions>
                <v-btn color="primary">Comprar</v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
      <!-- <router-view /> -->
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'

const isDrawerOpen = ref(false)
</script>
