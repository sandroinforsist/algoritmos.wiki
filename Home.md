void bubleSortD(TFila * primeiro){
    TFila * atual, * ultimo;
    int temp;    
    for (ultimo = primeiro; ultimo->prox != NULL;ultimo = ultimo->prox){
        for  (atual = primeiro; atual->prox != NULL; atual = atual->prox){
            if (atual->info > atual->prox->info){
                temp = atual->info;
                atual->info = atual->prox->info;
                atual->prox->info = temp;
            }
        }
    }   
}