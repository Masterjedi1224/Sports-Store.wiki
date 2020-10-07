# Update RestDataSource File:
##       Rest Data Source File:
    import Axios from "axios";
    import { RestUrls } from "./Urls";

    export class RestDataSource {
         GetData = async( dataType**, params** ) => this.SendRequest("get", RestUrls[ dataType ]**, params** );

         SendRequest = ( method, url**, params** ) => Axios.request( { method, url**, params** } );
    }

# Update Action Creators File:
##      Action Creators File:
     import { ActionTypes } from "./Types";
     import { RestDataSource } from "./RestDataSource";

     const dataSource = new RestDataSource();

     export const loadData = ( dataType**, params** ) => ( {
            type: ActionTypes.DATA_LOAD,
            payload: dataSource.GetData( dataType**, params** ).then( 
                response => ( {
                     dataType,
                     data: response.data**,**
                     **total: Number( response.headers["x-total-count"]), **
                     **params**
                ) }
            )
     } )

# Update Shop Reducer
##      Shop Reducer
     import { ActionTypes } from "./Types";

     export class ShopReducer = ( storeData, action ) => {
           switch( action.type ) {
               case ActionTypes.DATA_LOAD: 
                   return {
                       ...storeData,
                       [action.payload.dataType] : action.payload.data,
                       [ `${action.payload.dataType}_total` ] : action.payload.total,
                       [ `${action.payload.dataType}_params` ] : action.payload.params
                    }
            }
      }

 