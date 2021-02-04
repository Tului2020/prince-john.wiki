```r
namespace :api, defaults: { format: :json } do
    resources :users, only: [:new, :create, :show, :edit, :update, :destroy]
    resources :stocks, only: [:index, :show]
  end

  root to: 'static_pages#root'
```