* dont use [json2ts](http://json2ts.com/) deprecated ;)
* use the new one: [jsontots](http://www.jsontots.com/)
You will get something like:

````ts
//You must add export in root interface, or it will not work.
export interface RootObject {
  code: number;
  status: string;
  copyright: string;
  attributionText: string;
  attributionHTML: string;
  etag: string;
  data: Data;
}
interface Data {
  offset: number;
  limit: number;
  total: number;
  count: number;
  results: Result[];
} ...
````
Just save it as comicsResponseInterface.ts
* create a class implementing that interface
* import { Comics } from 'comicsResponseInterface';

````ts
  loadComicData() {
    this.connection.loadComicData('')
      .subscribe((value: Comics) => {
          this.comicsList = value.data.results;
        },
        (error) => console.error(error));
  }
````
* profit