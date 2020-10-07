# Create one reducer:
##   Shop Reducer
    import { ActionTypes } from "./Types";
   
    export const ShopReducer = ( storeData, action ) => {
           switch( action.type ) {
                case ActionTypes.DATA_LOAD:
                      return {
                           ...storeData, [ action.payload.dataType ] : action.payload.data
                       }

                 default:
                       return storeData || {}
             }
       }

# Create another Reducer
##          Cart Reducer
    import { ActionTypes } from "./Types";

    export const CartReducer = ( storeData, action ) => {
        let newStore = { cart: [], cartItems: 0, cartPrice: 0, ...storeData };

        switch( action.type ) {
               case ActionTypes.CART_ADD:
                   const p = action.payload.product;
                   const q = action.payload.quantity;

                   let existing = newStore.cart.find( item => item.product.id === p.id);
                   if( existing ) {
                       existing.quantity += q;
                    }
                    else
                    {
                        newStore.cart = [...newStore.cart, action.payload];
                    }
                        
                    newStore.cartItems += q;
                    newStore.cartPrice = p.price * q;
       
                    return newStore;

             default:
                  return storeData || {};
        }
   }

# Create Combined Reducer
##      Combined Reducer           
    export const CombinedReducer = ( ...reducers ) => ( storeData, action ) => {
      for( let i =0; i < reducers.length; i++ ) {
          let newStore = reducers[i]( storeData, action );
          if( newStore !== storeData ) {
                return newStore;
          }
       }

       return storeData;
     }

# Update the data store to use combined reducers
##      Data Store
    import { createStore } from "redux";
    import { ShopReducer } from "./ShopReducer";
    import { CartReducer } from "./CartReducer";
    import { CombinedReducer } from "./CombinedReducer";

    export const DataStore = createStore( CombinedReducer( ShopReducer, CartReducer ) ); 
                   