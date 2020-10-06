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
   
        
