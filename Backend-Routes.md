```r
namespace :api, defaults: { format: :json } do
    resources :users, only: [:new, :create, :show, :edit, :update, :destroy]
    resources :stocks, only: [:index, :show]
  end

root to: 'static_pages#root'
```
``` js
                api_users POST   /api/users(.:format)                                                                     api/users#create {:format=>:json}
             new_api_user GET    /api/users/new(.:format)                                                                 api/users#new {:format=>:json}
            edit_api_user GET    /api/users/:id/edit(.:format)                                                            api/users#edit {:format=>:json}
                 api_user GET    /api/users/:id(.:format)                                                                 api/users#show {:format=>:json}
                          PATCH  /api/users/:id(.:format)                                                                 api/users#update {:format=>:json}
                          PUT    /api/users/:id(.:format)                                                                 api/users#update {:format=>:json}
                          DELETE /api/users/:id(.:format)                                                                 api/users#destroy {:format=>:json}
               api_stocks GET    /api/stocks(.:format)                                                                    api/stocks#index {:format=>:json}
                api_stock GET    /api/stocks/:id(.:format)                                                                api/stocks#show {:format=>:json}
                     root GET    /                                                                                        static_pages#root
```