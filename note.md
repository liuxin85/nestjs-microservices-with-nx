npx create-nx-workspace@latest nestjs-microservices

nx add @nx/nest

nx g @nx/nest:app apps/api-gateway

nx serve api-gateway


nx g @nx/nest:app apps/products

nx serve products

if serve is not success, you can run `nx reset` and `nx graph`

nx run-many -t serve --all

nx build products

nx test products