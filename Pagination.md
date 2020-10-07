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

# Create a Data Getter File - to get the current urls parameters and compare it with the Data Stores data:
##       Data Getter File: 
     import React, { Component } from "react";
     import { DataTypes } from "./Types";

     export class DataGetter extends Component {
        render() {
           return <React.Fragment>{ this.props.children }</ReactFragment>
        }


       componentDidUpdate = () => this.getData();
       componentDidMount = () => this.getData();

      getData = () => {
         const dsData = this.props.product_params || {};
         const rtData = {
               _limit: this.props.pageSize || 5,
               _sort: this.props.sortKey || "name",
               _page: this.props.match.params.page || 1,
               _category_like: ( this.props.match.params.category || "" ) === "all" ? "" : this.props.match.params.category
         }

         if(Object.keys(rtData).find( key => dsData[key] !== rtData[key] ) ) {
               this.props.loadData( DataTypes.PRODUCTS, rtData )
               
         }
      }
      