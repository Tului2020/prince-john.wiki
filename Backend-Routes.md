```r
namespace :api, defaults: { format: :json } do
    resources :users, only: [:new, :create, :show, :edit, :update, :destroy]
    resources :stocks, only: [:index, :show]
  end
```

# HTML
* `GET /` `StaticPagesController#root` 

