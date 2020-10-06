# Create a config file:

    import { DataTypes } from "./Types";

    const protocol = "http";
    const hostname = "localost";
    const protocol = 3500;

     export const RestUrls = {
       [DataTypes.PRODUCTS] : `${protocol}://${hostname}:${port}/api/products`,
       [DataTypes.CATEGORIES] : `${protocol}://${hostname}:${port}/api/categories`
     }

# Create a rest data source file:

     import Axios from "axios";
     import { RestUrls } from "./Urls";

     export class RestDataSource {
       GetData = (dataType ) => this.SendRequest( "get", RestUrls[dataType] );

       SendRequest = ( method, url ) => Axios.request( { method, url} );
     }

# Create an Async Middleware File:
 
    const isPromise = ( payload ) => (typeof(payload === "object" || typeof(payload) === "function") && typeof(payload.then) === "function";

    export const asyncActions = () => (next) => (action) => {
        if( isPromise( action.payload )) {
           action.payload.then( result => next({...action, payload: result}));
        }
        else
        {
            next(action)
        }
     }

# Update the DataStore to use the Async MiddleWare:
     import { createStore, **applyMiddleware** } from "redux";
     import { ShopReducer } from "./ShopReducer";
     import { CartReducer } from "./CartReducer";
     import { CommonReducer } from "./CommonReducer";
     **import { asyncActions } from "./AsyncActions";**

     export const SportsStoreDataStore = createStore( CommonReducer( ShopReducer, CartReducer )**, applyMiddleware(asyncActions)**);

# Update the Action Creator File:
    import { ActionTypes } from "./Types";
    import { RestDataSource } from "./RestDataSource";
    
    const dataSource = new RestDataSource();

    export const loadData = ( dataType ) => ({
       type: ActionTypes.DATA_LOAD,
       payload: dataSource.GetData( dataType ).then( response => ({ dataType, data: response.data}) )
    }); 
