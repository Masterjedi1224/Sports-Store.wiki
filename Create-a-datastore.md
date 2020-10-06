# Create a Types file to hold the data and action types:
    export const DataTypes = {
        CATEGORIES : "categories",
        PRODUCTS : "products"
     }

     export const ActionTypes = {
        DATA_LOAD : "data_load",
     }

# Create a Action Creators File:
     import { ActionTypes } from "./Types";
     import { RestDataSource } from "./RestDataSource";

     const dataSource = new RestDataSource();

     export const loadData = ( dataType ) => ({
          type: dataType,
          payload: dataSource.GetData( dataType ).then( response => ( { dataType, data: response.data } ))
      });

# Create a Reducers file
    import { ActionTypes } from "./Types";
    
    export const ShopReducer = ( storeData, action ) => {
         switch( action.type ) {
             case ActionTypes.DATA_LOAD:
                   return {
                       ...storeData, [ action.payload.dataType ] : action.payload.data
                   }
             default:
                  return storeData|| {}
          }
     }

# Create Data Store File:
      import { createStore } from "redux";
      import { ShopReducer } from "./ShopReducer";
      
      export const DataStore = createStore( ShopReducer );

# Main App
   

# Add A Shop Connector Class to Connect the MainApp to the DataStore

# Add DataStore to App File:
      import React, { Component } from "react";
      import { DataStore from "./data/DataStore";
      import { Provider } from "react-redux";

      export default class App extends Component {
          render() {
              return (
                        <Provider store={ DataStore }>
                             ... Content
                         </Provider>
                      )
           }
       }
                     
   
                         
      
        
