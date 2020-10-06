# Create Shop Connector Class
      import React, { Component } from "react";
      import { Switch, Route, Redirect } from "react-router-dom";
      import { connect } from "react-redux";
      import { loadData } from '../data/Types
      import { Component } from "./PathToComponent";

      const mapStateToProps = ( dataStore ) => ({
          ...dataStore
      });

      const mapDispatchToProps = {
          loadData
      }

      const RouteSwitcher extends Component {
           render() {
             return 
                  ( <Switch>
                      <Route
                         path="/path"
                         render={ (routeProps) => 
                           <Component></Component
                          }
                       />
                       <Redirect to="path-to-redirect"></Redirect>
                    </switch>
                    )
             }

             componentDidMount() {
                this.props.loadData(DataTypes.DataType);
             }
       }

       export const Connector = connect( mapStateToProps, mapDispatchToProps )( RouteSwitcher);
       
# Update App File to Use Connector
        import React, { Component } from "react";
        import { DataStore } from "./data/DataStore";
        import { Provider } from "react-redux":
        import { BrowserRouter as Router, Route, Switch, Redirect } from "react-router-dom";
        import  { Connector } from "./Connector";
  
        export default class App extends Component {
             render() {
                return (
                          <Provider store={ DataStore }>
                             <Router>
                               <Switch>
                               <Route
                                  path="/to-path"
                                  component={ Connector }
                               />
                              <Redirect to="redirect-to">
                            </switch>
                           </Router>
                         </Provider>
                        )
               }
           }