baseURL : localhost:3000/text/

- @Get('/GameIntro') : String
- @Get('/getProlog') : String
- @Get('/getEnding11') : String
- @Get('/getEnding10') : String
- @Get('/getEnding01') : String
- @Get('/getEnding00') : String
- @Get('/getCat1') : CatDto {
	character1: string;
	character2: string;
	character3: string;
	info: string;
}
- @Get('/getCat2') : CatDto
- @Get('/getCat3') : CatDto
- @Get('/getCat4') : CatDto
- @Get('/getCat5') : CatDto
- @Get('/getCat6') : CatDto
- @Get('/getCat7') : CatDto